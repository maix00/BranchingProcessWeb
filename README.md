# BranchingProcessWeb

Website, readable-proof HTML, illustrations and portable display components.
No Lean library or numerical model implementation is maintained here. Consume
pinned metadata, proof snapshots and Sim result artifacts; simulations are not
run by the website build. Historical source revisions and asset hashes remain
unchanged. The canonical site remains https://maix00.github.io/BranchingProcess/.

Run `npm ci --prefix scripts/docs/math-renderer`, then `node scripts/build-pages-site.mjs` to build and validate static routes.
The local split keeps `docs/visualizer/` as the deploy directory. External source
links are pinned to Core/Research revisions; rendering is not theorem checking.
Publishing/Pages ownership is switched only after the coordinated checkpoint.
