# palette

Built in [OKLab](https://bottosson.github.io/posts/oklab/), so a step in
lightness is roughly a step in what the eye sees.

| Constant | Value | Is |
| --- | --- | --- |
| `MIN_STEP` | `0.11` | Smallest lightness gap allowed between touching squares |
| `L_FLOOR` | `0.32` | Bottom of the ramp |
| `L_CEIL` | `0.94` | Top of the ramp |

One colour per square, innermost first, along a monotonic lightness ramp that
starts somewhere random and runs in a random direction. Leftover room is
scattered across the gaps, so the ramp is never mechanically even. Hue drifts
across the whole ramp rather than jumping per step, and chroma is set as a
fraction of what sRGB holds at that lightness and hue.

Only chroma is ever trimmed to fit sRGB, which moves a colour toward grey but
never lighter or darker — so the lightness gaps survive to the canvas. A
composition can come out dark, pale or near-grey; it cannot come out reading as
fewer squares than it has.
