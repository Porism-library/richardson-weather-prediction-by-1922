# Transcription conventions: Weather prediction by numerical process

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/richardson-weather-prediction-by-1922-glyphs.png`.

## Glyphs

- **a / α**: Latin italic a is the single-storey Modern italic form: a round bowl with a stem on the right, no top arch; α has no stem, its loop open at the right with a short tail flicking up. At small sizes (subscripts, the table on PDF 244) the two are very close, so let meaning decide. α is a coefficient (α_p, α_ρ, α_μ, Ch. 4/5); a is the earth's radius. Write: `a, \alpha`. (see PDF 60, 242, 244)
- **p / ρ**: p (pressure) is an italic p with a serifed straight descender; ρ (density) is round with a curved descender and no serif. Both often subscripts side by side. Write: `p, \rho`. (see PDF 60)
- **v / ν**: v (velocity) is the Modern italic v with a rounded, curled right arm; ν (liquid water per mass) is narrower, upright, with a straight sharp-pointed left stroke. γ_v uses Latin v. Write: `v, \nu`. (see PDF 242, 244)
- **u / υ**: u (thermal capacity per volume, Ch. 4/10) has a right-hand stem with a serif foot; υ (internal energy per mass, Ch. 4/5) is a smooth open cup with no stem, curled at the right top. Write: `u, \upsilon`. (see PDF 242, 244)
- **v / υ**: In this type υ (internal energy per mass, Ch. 4/5) and italic Latin v (velocity) are almost the same shape: both rounded at the bottom and curled at the top right. They stand side by side in the energy equations of Ch. 4/5 and Ch. 5 (e.g. PDF 56, eqs (8)-(10): '½v² + ψ + υ', 'ρυ'), so shape will not separate them; decide by meaning: a scalar internal energy per mass added to ½v² + ψ, or multiplied by ρ as energy per volume, is υ; velocity components (v_x, v_y) and γ_v are Latin v; the velocity vector is Clarendon (bold) v. Greek ν (liquid water per mass) has a pointed bottom and is easy to tell from both. Write: `v, \upsilon`. (see PDF 56, 242, 244)
- **w / ω**: w (mass of water-substance per volume) has pointed bottoms and a curled left top; ω (angular velocity of earth) is rounded at the bottom, its two lobes open at the top. Write: `w, \omega`. (see PDF 242, 244)
- **x / χ**: x is the curly Modern italic x (two arcs back to back); χ (theory of stirring, Ch. 4/8/0) is upright with straight crossing strokes, one descending below the line. Write: `x, \chi`. (see PDF 242, 244)
- **ϵ / e**: Energy per mass is a lunate epsilon (ϵ: open crescent with a middle bar), not ε and not ∈; e (base of logarithms) is a closed-eye italic e. No set-membership sign ∈ was seen in the book. Write: `\epsilon, e`. (see PDF 244, 242)
- **k / κ**: k (thermal conductivity) has a tall ascender; κ (molecular diffusivity, Ch. 4/9/8) is x-height only. Write: `k, \kappa`. (see PDF 242, 244)
- **σ / o**: σ (entropy per mass) has a horizontal tail at the top right; no italic o is used as a variable. Write: `\sigma`. (see PDF 244)
- **ϕ**: Latitude is the closed-loop phi with a vertical stroke (ϕ): \phi in LaTeX, not \varphi. Write: `\phi`. (see PDF 242, 244)
- **∂ / δ / d**: ∂ round differential, δ finite-difference operator (Greek delta, closed loop with a hooked top), d upright-stem italic d; all three occur, often in one formula. Write: `\partial, \delta, d`. (see PDF 242, 244)
- **𝔪**: Mass of molecule is a black-letter (Fraktur) m, distinct from italic m (momentum per volume); cited to p. 37 (PDF 55). Write: `\mathfrak{m}`. (see PDF 242, 55)
- **Clarendon vectors**: Vectors in heavy (Clarendon) type, Ch. 12/5. Write: `\mathbf{v}`. (see PDF 247)
- **Coptic letters dalda, mi, shai, janja**: Ch. 12/2 names these as Coptic letters (dalda: correction to surface temperature, Ch. 8/2/15; mi: flux of heat at the interface, Ch. 4/8/4; shai: conductivity of soil to soil-water; janja: porosity of soil to vapour, Ch. 4/10/2). Write them as Unicode Coptic in a text box: ⲇ (U+2C87), ⲙ (U+2C99), ϣ (U+03E3), ϫ (U+03EB); a macro per letter is advised so the choice can be changed in one place. Write: `\text{ⲇ}, \text{ⲙ}, \text{ϣ}, \text{ϫ}`. (see PDF 245) One macro each: `\copticdalda, \copticmi, \copticshai, \copticjanja`. (Settled 2026-12-30 from the list of open questions.)
- **capital Greek of Ch. 12/2**: The upper part of Ch. 12/2 (PDF 245) lists upright capitals Γ, Δ, Θ, Λ, Π, Ξ, Σ, Ψ, Φ, Υ, Ω (Δ 'increase of', distinct from δ the finite-difference operator). Υ (with Φ, relating to vertical velocity in the stratosphere, Ch. 6/6 #22) is printed with curled arms (the ϒ form): write it as Upsilon, never Latin Y. Ψ (pressure in water in soil, Ch. 4/10/2) also has curled arms and looks much like it; write it as Psi. Which of the two curled signs is which has been read only at page scale: check them at zoom against their uses in Ch. 4/10/2 and Ch. 6/6 before settling. Write: `\Gamma, \Delta, \Theta, \Lambda, \Pi, \Xi, \Sigma, \Psi, \Phi, \Upsilon, \Omega`. (see PDF 245) Checked: the Ψ of Ch. 4/10/2 has a straight stem rising between its arms, the Υ of Ch. 6/6 has none. (Settled 2026-12-30 from the list of open questions.)
- **Coptic 'he'**: Latent heat of evaporation per mass; a bold hooked sign like a small ɤ, named 'he' in the book. Its Unicode/Coptic identity is not certain (perhaps Coptic hori ϩ in an old form). Write: `\text{ϩ}`. (see PDF 245) The Coptic hori, by the macro `\coptiche`; the book names the sign. (Settled 2026-12-30 from the list of open questions.)
- **invented signs of Ch. 12/2**: Vapour density in soil: an F with curved hooks (script F); rate of evaporation from leaf: a small leaf/heart-shaped sign with a stem; partition coefficient of W. Schmidt: three stacked wavy lines (≋); Stefan's constant: a reversed C (Ↄ); absorptivity per density: a small-capital Λ; scatterivity per density: a struck-through script f; emissivity of the interface: a ȣ-like loop sign. LaTeX forms to be chosen by a reviewer (one macro per sign advised). Write: `\mathcal{F}, \heartsuit, ≋, Ↄ, ᴧ, ꞙ, ȣ`. (see PDF 245) One macro each in main.ptx: `\soilvapourdensity, \leafevaporation, \schmidtpartition, \stefanconstant, \absorptivity, \scatterivity, \interfaceemissivity`. (Settled 2026-12-30 from the list of open questions.)
- **raised decimal point**: Numbers print with a raised decimal point (8·41). It is written as an ordinary point on the line, 8.41, in text and in mathematics. Equation numbers such as (5·2) and (6·4) keep the raised point. Write: `8.41`. (see PDF 60) (Settled by the maintainer, 2026-12-30: clearer for a modern reader, who may take 8·41 for a product.)

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
