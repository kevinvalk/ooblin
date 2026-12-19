<script lang="ts">
  import type { IpmiStatus } from "../../bindings/core";
  import type { Connection } from "../../connection";
  import { powerRow } from "../Power.svelte";
  import Network from "../Network.svelte";

  let { data, connection }: { connection: Connection; data?: IpmiStatus } = $props();
</script>

<section>
  <h2>Server</h2>
  <dl class="card">
    {@render powerRow(connection.power?.state)}
    <div><dt>System ID</dt><dd class="font-mono">{data?.system_id}</dd></div>
  </dl>
</section>

<section>
  <h2>BMC</h2>
  <dl class="card">
    <div><dt>Manufacturer</dt><dd>{data?.manufacturer}</dd></div>
    <div title="The manufacturer's number for the board or the BMC."><dt>Product ID</dt><dd class="font-mono">{data && `0x${data.product_id.toString(16).toUpperCase().padStart(4, "0")}`}</dd></div>
    <div><dt>Firmware version</dt><dd>{data?.info.version}</dd></div>
    <div><dt>IPMI version</dt><dd>{data?.ipmi_version}</dd></div>
  </dl>
</section>

<Network ports={data?.ports} />
