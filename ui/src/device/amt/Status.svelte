<script lang="ts">
  import type { Status } from "../../bindings/core";
  import type { Connection } from "../../connection";
  import { powerRow } from "../Power.svelte";
  import Network from "../Network.svelte";

  let { data, connection }: { connection: Connection; data?: Status } = $props();
</script>

<section>
  <h2>Device</h2>
  <dl class="card">
    <div><dt>Name</dt><dd>{data?.info.name}</dd></div>
    {@render powerRow(connection.power?.state)}
    <div><dt>System ID</dt><dd class="font-mono">{data?.system_id}</dd></div>
  </dl>
</section>

<section>
  <h2>Intel AMT</h2>
  <dl class="card">
    <div><dt>Version</dt><dd>{data && data.info.version + (data.info.build ? ` (build ${data.info.build})` : "")}</dd></div>
    <div><dt>Control mode</dt><dd>{data?.info.control_mode}</dd></div>
    <div><dt>Certificate</dt><dd class="font-mono text-xs/5">{data?.info.fingerprint}</dd></div>
  </dl>
</section>

<Network ports={data?.ports} />
