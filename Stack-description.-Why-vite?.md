# Why Vite?

**Short answer: Vite is faster (in comparison with Vue-CLI/Webpack).**

Vite is significantly faster in development mode due to the HMR implementation and usage of the routing-based serving. It provides a simpler build configuration pipeline in comparison with vue-cli.

One more significant advantage - Vite works well with Vue.js, because they have the same origin.

## References

### Several benchmark examples to prove the "fast" thesis:

- According to the official Vite documentation, Vite's build process is faster than traditional bundlers like webpack because it uses native ES modules and avoids unnecessary work during development. (Source: https://vitejs.dev/guide/why.html#faster-development-server)
- [Vite-benchmark repo](https://github.com/vitejs/vite-benchmark/tree/main/cases/perf-2)
- [Just tests from users](https://refine.dev/blog/what-is-vite-vs-webpack/)

### Arguments against:

- Benchmark: https://betterprogramming.pub/is-vite-really-faster-than-webpack-b414f6cc751c (React)
- Webpack argues in **development mode** on everything: ts, linting

## Our benchmarks (NP):

| Description             | dev (first) | dev (upd) | build |
| ----------------------- | ----------- | --------- | ----- |
| Node 18, vite (v.4.3.9) | 325ms       | ~0        | 57s   |
| Node 18, vue-cli        | 37838ms     | 1860ms    | 22s   |

## Other factors

| Vite                            | Vue-CLI                                 |
| ------------------------------- | --------------------------------------- |
| easy setup out of the box       | easy warnings and errors out of the box |
| fast in dev mode (HMR)          |                                         |
| tools, that work out-of-the-box | more flexible tools                     |

## Appendix

### Several quotes out of the docks

> Vite pre-bundles dependencies using esbuild. esbuild is written in Go and pre-bundles dependencies 10-100x faster than JavaScript-based bundlers. ([reference](https://vitejs.dev/guide/why.html#slow-server-start))

> Vite serves source code over native ESM. ([reference](https://vitejs.dev/guide/why.html#slow-server-start))

> Vite's current plugin API isn't compatible with using esbuild as a bundler. In spite of esbuild being faster, Vite's adoption of Rollup's flexible plugin API and infrastructure heavily contributed to its success in the ecosystem. For the time being, we believe that Rollup offers a better performance-vs-flexibility tradeoff. ([reference](https://vitejs.dev/guide/why.html#why-not-bundle-with-esbuild))

