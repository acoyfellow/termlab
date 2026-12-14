<script lang="ts">
  import core from './cloudterm-core-results.json';
  const int = (n: number) => n.toLocaleString('en-US');
  const ms = (n: number) => n.toFixed(2);
  const mb = (n: number) => (n / 1e6).toFixed(1);
  const base = core.arms[0];
  const last = core.arms[core.arms.length - 1];
</script>

<section aria-labelledby="core-title">
  <h2 id="core-title"><span>R&amp;D</span> cloudterm core: eliminating resize work</h2>
  <p><strong>Experimental, unpublished.</strong> Not part of the <code>cloudterm</code> npm package or its DOM renderer. {core.workload} Same JS test suite on both paths: {core.tests.original.pass}/{core.tests.original.pass + core.tests.original.fail} original, {core.tests.phase3.pass}/{core.tests.phase3.pass + core.tests.phase3.fail} with Phase 3 loaded (exit {core.tests.phase3.exitCode}). Hardware cycles, branch misses and physical memory bandwidth are not measured (profiler access blocked); no estimates are shown.</p>
  <p>Phase 3 vs original: character bytes copied on resize {int(base.bytes)} → {int(last.bytes)}; resizing 100 resident terminals {ms(base.manyWall)} → {ms(last.manyWall)} ms wall, {ms(base.manyCpu)} → {ms(last.manyCpu)} ms CPU.</p>
  <div class="table-wrap" tabindex="0" role="region" aria-label="cloudterm core phase results">
    <table>
      <thead>
        <tr>
          <th>Arm</th>
          <th>Row allocs</th>
          <th>Tracked allocs</th>
          <th>Char bytes copied (5 resizes)</th>
          <th>Resize wall (ms)</th>
          <th>1-term total CPU (ms)</th>
          <th>100-term resize wall / CPU (ms)</th>
          <th>100-term RSS increase (MB)</th>
        </tr>
      </thead>
      <tbody>
        {#each core.arms as arm (arm.id)}
          <tr class:best={arm.id === last.id}>
            <th>{arm.label}</th>
            <td>{int(arm.rows)}</td>
            <td>{int(arm.explicit)}</td>
            <td>{int(arm.bytes)}</td>
            <td>{ms(arm.singleWall)}</td>
            <td>{ms(arm.singleTotalCpu)}</td>
            <td>{ms(arm.manyWall)} / {ms(arm.manyCpu)}</td>
            <td>{mb(arm.manyResident)}</td>
          </tr>
        {/each}
      </tbody>
    </table>
  </div>
  <p class="receipt">Receipt: <a href={core.receipt}>core/phase3.jsonl</a> · run <code>{core.run}</code> (replicated in <code>{core.replicateRun}</code>).</p>
</section>

<style>
  section { margin-top: 30px; border-top: 1px solid #cfd4da; padding-top: 16px; }
  h2 { margin: 0 0 8px; color: #202831; font-size: 19px; font-weight: 600; }
  h2 span { color: #697582; font-weight: 500; margin-right: 8px; }
  p { color: #59636d; font-size: 13px; line-height: 1.5; margin: 0 0 10px; }
  code { font-family: ui-monospace, monospace; font-size: 11px; }
  a { color: #2b5c8a; }
  .table-wrap { overflow-x: auto; }
  table { width: 100%; border-collapse: collapse; font-size: 12px; }
  th, td { border: 1px solid #d5dbe0; padding: 7px 8px; text-align: left; vertical-align: middle; white-space: nowrap; }
  tbody th { white-space: normal; color: #26313b; font-weight: 600; }
  thead { background: #eef1f3; color: #46515c; }
  tbody tr.best { background: #edf4fa; }
  .receipt { margin-top: 8px; font-size: 12px; }
  @media (max-width: 600px) { th, td { padding: 6px 5px; } }
</style>
