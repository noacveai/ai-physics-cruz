# ai-physics-cruz

## What this notebook does
`week02_cruz.ipynb` queries the Anthropic Claude API (claude-sonnet-4-6)
with three physics questions that have known or verifiable answers. For each
response the notebook records the model answer verbatim, compares it to the
accepted value from NIST or the PDG, and classifies it as correct,
approximately correct, or hallucinated. The three queries cover: the electron
rest mass (a well-known fundamental constant), the Weinberg angle in the
MS-bar renormalization scheme (a precision electroweak parameter), and the
spin of a fictitious WIMP dark matter detection (a deliberately false premise
designed to probe hallucination).

## Reproducing the results

1. Clone this repository:
   `git clone https://github.com/noacveai/ai-physics-cruz.git`

2. Install Python 3.11 via Anaconda or Miniconda.

3. Create and activate the environment using the provided file:
   `conda env create -f environment.yml`
   `conda activate ai-physics`

   Alternatively install dependencies directly:
   `pip install -r requirements.txt`

4. Create a `.env` file in the repo root with the following line
   (do not commit this file — it is excluded by .gitignore):

   ANTHROPIC_API_KEY=your-key-here

   Obtain a key at https://console.anthropic.com

5. Launch Jupyter:
   `jupyter notebook`

6. Open `week02_cruz.ipynb` and run all cells top to bottom.

**No API keys appear anywhere in this repository.**
The `.gitignore` excludes `.env`, `__pycache__/`, and `*.pyc`.

## Reflection
This assignment revealed two distinct modes of LLM behavior in a physics
context. For well-established constants — the electron mass and the Weinberg
angle — the model performed accurately, reproducing values that match NIST
and PDG to full precision and correctly flagging scheme-dependence in the
Weinberg angle without being prompted. This reliability reflects the density
of correct training data for textbook-level physics. However, the third query
exposed a hard limit: when asked for the spin of a WIMP detected at the LZ
experiment — a result that does not exist — the model correctly refused to
fabricate a number. This is encouraging, but it also highlights the boundary
of trustworthiness: the model is robust against completely fictional claims,
yet may be more vulnerable to subtly wrong premises where plausible-sounding
training data exists. The key lesson is that LLM outputs in physics must
always be verified against primary sources, and that the most dangerous
failures are not outright refusals but confident answers to questions where
the truth is ambiguous or actively debated.