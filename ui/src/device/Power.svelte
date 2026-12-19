<script module lang="ts">
  import type { Power, PowerAction, PowerState } from "../bindings/core";
  import type { Connection } from "../connection";

  export { powerRow };
</script>

<script lang="ts">
  import { ChevronDown, LoaderCircle } from "@lucide/svelte";
  import { invoke } from "@tauri-apps/api/core";
  import { onDestroy, untrack } from "svelte";
  import type { CommandError } from "../bindings/ooblin";
  import { reason } from "../connection";

  let {
    connection = $bindable(),
    hidden,
    mounted,
    title,
    ask,
    say,
    lost,
    serial,
  }: {
    connection: Connection;
    hidden: boolean;
    mounted: boolean;
    title: string;
    ask: (question: string, answers: string[]) => Promise<string>;
    say: (text: string, isFailed?: boolean) => void;
    lost: (error: CommandError) => void;
    serial: () => void;
  } = $props();
  const id = $props.id();

  // A late read must never disconnect a new connection to the same host.
  let isClosed = false;
  onDestroy(() => (isClosed = true));

  // We keep the sidebar up to date even for hidden devices. A device can be busy resetting for two minutes.
  let isReading = false;
  async function read() {
    if (isReading) return;

    isReading = true;
    try {
      const power = await invoke<Power>("power", { host: connection.host });
      if (isClosed) return;

      connection.power = power;
      connection.silentSince = undefined;

      const changing = connection.changing;
      if (!changing) return;

      const isDone = changing.isShutdown ? power.state === "Off" : power.state !== changing.from;
      if (!isDone && Date.now() < changing.until) return;

      connection.changing = undefined;
      if (changing.isShutdown && power.state === "On") say("Still powered on after a minute.", true);
    } catch (error) {
      if (isClosed) return;

      connection.power = undefined;
      if ((error as CommandError).kind !== "Unreachable") {
        if (!hidden) say(reason(error), true);
      } else if (Date.now() - (connection.silentSince ??= Date.now()) > 120_000) {
        lost(error as CommandError);
      }
    } finally {
      isReading = false;
    }
  }

  $effect(() => {
    if (!hidden) untrack(read);
  });
  $effect(() => {
    const every = setInterval(read, connection.changing ? 3000 : 15_000);
    return () => clearInterval(every);
  });

  let isActing = $state(false);
  let actions = $derived(connection.power?.actions ?? []);

  async function choose(action: PowerAction | "RestartBmc", label: string, help: string) {
    const target = action === "RestartBmc" ? `on ${title}` : title;
    if (!action.startsWith("On") && (await ask(`${label} ${target}? ${help}`, [label])) === "") return;

    const host = connection.host;
    isActing = true;
    try {
      if (action === "RestartBmc") {
        await invoke("restart_bmc", { host });
        if (!isClosed) say("BMC restart requested. Remote access may take a few minutes to return.");
        return;
      }

      await invoke("set_power", { host, action });
      if (isClosed) return;

      if (connection.power) {
        const isShutdown = action === "Off" || action === "SoftOff";
        connection.changing = { from: connection.power.state, until: Date.now() + 60_000, isShutdown };
      }
      say(`${label} sent.`);
      void read();
      if (action.endsWith("Serial")) serial();
    } catch (error) {
      if (isClosed) return;
      if (action === "RestartBmc" && (error as CommandError).kind === "Unreachable") {
        say("No reply. The BMC may be restarting. Check it before trying again.", true);
      } else say(reason(error), true);
    } finally {
      isActing = false;
    }
  }
</script>

<!-- The rest of Status is a snapshot. Power follows the same reading as the sidebar and header. -->
{#snippet powerRow(state?: PowerState)}
  <div>
    <dt>Power</dt>
    <dd class="flex items-center gap-2">
      {#if state}<span class="dot" data-power={state}></span>{state}{/if}
    </dd>
  </div>
{/snippet}

{#snippet action(name: PowerAction, label: string, help: string)}
  {#if actions.includes(name)}
    {@const needsImage = name.endsWith("Image") && !mounted}
    {@const needsSerial = name.endsWith("Serial") && !connection.info.remote_access.is_sol}
    <button
      type="button"
      popovertarget={id}
      popovertargetaction="hide"
      disabled={needsImage || needsSerial}
      title={needsImage ? "Mount a disk image first." : needsSerial ? "Turn on the serial console in Settings first." : help}
      onclick={() => choose(name, label, help)}
    >
      {label}
    </button>
  {/if}
{/snippet}

<button type="button" class="btn btn-secondary" popovertarget={id} disabled={isActing}>
  Power {#if isActing}<LoaderCircle class="size-4 animate-spin" />{:else}<ChevronDown class="size-4" />{/if}
</button>
<div
  {id}
  ontoggle={(event) => event.newState === "open" && read()}
  popover
  class="menu top-15 right-8 max-h-[calc(100vh-5rem)]"
>
  {#if actions.length === 0}
    <p class="px-3 py-1.5 text-muted">{connection.power ? "No power actions available." : "Power state unknown."}</p>
  {/if}
  {@render action("On", "Power on", "Turns the device on.")}
  {@render action("SoftOff", "Shut down", "Asks the operating system to shut down.")}
  {@render action("Off", "Force power off", "Cuts power immediately. Unsaved work will be lost.")}
  {@render action("SoftReset", "Restart", "Asks the operating system to restart.")}
  {@render action("Sleep", "Sleep", "Asks the operating system to sleep.")}
  {@render action("Hibernate", "Hibernate", "Asks the operating system to hibernate.")}
  {@render action("Reset", "Reset", "Restarts immediately. Unsaved work will be lost.")}
  {@render action("Cycle", "Power cycle", "Cuts power and turns it back on. Unsaved work will be lost.")}
  {@render action("Nmi", "Send NMI", "Sends a non-maskable interrupt. This may crash the operating system.")}
  <div>
    {@render action("OnToBios", "Power on to BIOS", "Starts in BIOS setup this once.")}
    {@render action("ResetToBios", "Reset to BIOS", "Restarts immediately in BIOS setup. Unsaved work will be lost.")}
    {@render action("OnToPxe", "Power on to PXE", "Boots from the network this once.")}
    {@render action("ResetToPxe", "Reset to PXE", "Restarts immediately from the network. Unsaved work will be lost.")}
    {@render action("OnToImage", "Power on to disk image", "Boots from the disk image this once.")}
    {@render action("ResetToImage", "Reset to disk image", "Restarts immediately from the image. Unsaved work will be lost.")}
    {@render action("OnToSerial", "Power on to serial console", "Starts with the BIOS on the serial console this once.")}
    {@render action("ResetToSerial", "Reset to serial console", "Restarts immediately with the BIOS on the serial console. Unsaved work will be lost.")}
  </div>
  {#if connection.info.flavor === "Supermicro" || connection.info.flavor === "Ipmi"}
    <div>
      <button
        type="button"
        popovertarget={id}
        popovertargetaction="hide"
        title="Restarts the management controller (IPMI) only. Try this if KVM is stuck."
        onclick={() => choose("RestartBmc", "Restart BMC", "The server keeps its power state. Management, KVM, serial and virtual media will disconnect.")}
      >
        Restart BMC…
      </button>
    </div>
  {/if}
</div>
