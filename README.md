# Manacher's Algorithm — Interactive Visual Monograph

A standalone, zero-scroll interactive visualizer tracing the algorithmic progression to **Manacher's linear-time $\Theta(n)$ palindrome algorithm** — from naive substring scanning, through 2D dynamic programming and $O(1)$-space center expansion, to Manacher's sentinel transform and live mirror envelope.

## Algorithmic Progression

| Approach | Time | Auxiliary Space | Underlying Data Structure Visualized |
| :--- | :--- | :--- | :--- |
| **Brute Force** | $O(n^3)$ | $O(1)$ | Exhaustive $(i, j)$ candidate matrix with inward pointers $(l, r)$ and live **redundant re-check echoes** |
| **DP Table** | $\Theta(n^2)$ | $\Theta(n^2)$ | Interactive 2D boolean table `dp[i][j]` with hatched unused lower half ($i > j$), diagonal length waves, `dp[i+1][j-1]` lookup conduits, and **Table ⇄ Pyramid** morph |
| **Expand Around Center** | $O(n^2)$ | $O(1)$ *(Optimal Space)* | Unified pixel-aligned string ribbon, continuous mirror laser, $2n - 1$ character & gap center nodes, and rising radius profile with zero heap allocation |
| **Manacher's Algorithm** | $\Theta(n)$ *(Optimal Time)* | $\Theta(n)$ | Sentinel array `T[0..2n]`, radius array `P[0..2n]` + pillars, active envelope `[L..C..R]`, `L`/`R` barrier walls, twin-span / `past L!` spill brackets, `R − i` distance caliper, and monotonic `R` meter |

## How Manacher's Algorithm Evolves from Expand Center

Expand Around Center achieves $O(1)$ space by expanding outward from each of the $2n - 1$ centers, but resets to radius `0` at every new center — re-comparing characters inside large palindromes already discovered ($O(n^2)$ worst case).

Manacher's Algorithm upgrades it in two steps:

1. **Sentinel Transform (`T[0..2n]`):** Insert `#` between every character so odd-length letter centers and even-length gap centers share one uniform index array `T` and radius array `P`, where `P[i]` equals the exact palindrome length in `s`.
2. **Rightmost Mirror Envelope (`[L .. C .. R]`):** Maintain the palindrome reaching furthest right. For any new index `i`:
   - **Mirror OFF (`i >= R`):** Outside `[L..R]` — falls back to Expand Center from radius `0`.
   - **Exact Mirror (`i < R` and `P[mir] < R - i`):** Left twin `mir = 2C - i` sits strictly inside wall `L`; inherits `P[i] = P[mir]` in $O(1)$ with zero inner comparisons.
   - **Touches Wall `L` (`P[mir] == R - i`):** Safe up to wall `R`; resumes probing strictly beyond `R`.
   - **Mirror Cut Off at Wall `R` (`P[mir] > R - i`):** Left twin spills past `L` where symmetry around `C` broke (`T[L-1] != T[R+1]`), so `P[i]` clamps to `min(R - i, P[mir])`.

Because every successful outward comparison past `R` advances `R` strictly rightward (capped at `2n`) and each center incurs at most one mismatch, total comparisons stay linear: $\Theta(n)$.

## Complexity & Constant-Factor Profile

| Approach | Best Time | Average Time | Worst Time | Aux Space | Heap Allocation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Brute Force** | $\Omega(n^2)$ | $O(n^2)$ | $O(n^3)$ | $O(1)$ | None (`5` registers) |
| **DP Table** | $\Theta(n^2)$ | $\Theta(n^2)$ | $\Theta(n^2)$ | $\Theta(n^2)$ | $n^2$ booleans ($\approx 50\%$ unused) |
| **Expand Center** | $\Omega(n)$ | $O(n)$ | $O(n^2)$ | $O(1)$ | None (`4` registers) |
| **Manacher** | $\Theta(n)$ | $\Theta(n)$ | $\Theta(n)$ | $\Theta(n)$ | Two linear arrays (`T` & `P`, $4n + 2$ slots) |

- **Cache Locality:** Expand Around Center and Manacher stream linearly through contiguous memory without the $O(n^2)$ diagonal stride cache misses of a 2D DP table.
- **Amortized Guarantee:** Manacher's live HUD tracks real-time comparisons skipped via mirror reflections against an equivalent Expand Around Center pass on `T`.

## Interface & Keyboard Shortcuts

- **Seamless Single-Canvas Layout:** Open flat-matte drafting stage with zero stacked card segments, floating approach dock (top-left), floating action buttons (top-right), and floating event-timeline transport capsule (bottom-center).
- **Color-Coded KaTeX Study Column:** Multi-line aligned formulas and prose bind symbol colors directly to the stage (`dp`/`P`/`s` teal, `i`/`l` amber, `j`/`r`/`R` coral, `c`/`C` violet, `mir`/inner cobalt, match jade, best gold). Collapses cleanly to full-bleed mode; synchronized code stays hidden in its own tab until requested.
- **Input Studio & Randomizer:** Direct typing with live longest-palindrome preview, curated specimen buttons (including `babad`, `bananas`, and `babcbabcbaccba`), and configurable random string generator.

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause |
| `←` / `→` | Step backward / forward |
| `R` / `Home` | Restart |
| `End` | Jump to answer |
| `1` `2` `3` `4` | Brute Force · DP Table · Expand Center · Manacher |
| `V` | Toggle DP Table ⇄ Symmetry Pyramid |
| `D` | Instant randomize input |
| `I` | Open Custom Input Studio |
| `E` / `C` / `M` | Toggle Explain / Code / Structure & Space tabs |
| `+` / `-` | Playback speed (`½×` – `4×`) |
| `Esc` | Close modal or collapse study panel |

## Run Locally

```bash
git clone https://github.com/Joshua-Divide/manachers-algorithm.git
cd manachers-algorithm
```

Open `index.html` directly in any modern browser (zero build step required; KaTeX and Google Fonts load from CDN with graceful offline fallback).
