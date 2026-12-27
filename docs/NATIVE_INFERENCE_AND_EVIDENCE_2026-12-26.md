# Model / systems integration: 2026-12-26

Native inference lab: https://auro-native-inference-lab.vercel.app/ (static production site, weights held separately).

Evidence-linked path:
1. Import exact model artifact (SHA-256 pinned) or load the operator's pinned local CPU checkpoint.
2. Keep user memory local. Browser encrypted note requires explicit save/unlock and selection for each inference. Python Nexus vault uses project-filtered source excerpts and authenticated audit receipts.
3. Inject bounded source context as untrusted evidence, never authority.
4. Run native neural generation; NOVAMINI uses WASM SIMD FP32 and 512M has experimental INT8 draft/FP32 verification for greedy inference.
5. Return raw unverified response separately from source evidence. Export hash-bound generation receipt (model, input/response/evidence digests and token counts). No automatic training or external action.

Verified small-sample results: NOVAMINI 4.64x SIMD decoding versus JS (3/3 matching reference greedy sequences), 512M speculative CPU 1.50x (6/6 matching reference greedy sequences). Both models 3/12 finance, 4/12 multilingual forced-choice, near chance; not production-quality. Actual browser and scoped vault tests passed, and 512M authenticated local HTTP smoke passed. 512M cloud endpoint remains unconfigured. No external model fallback and no autonomous finance execution.

Source and evidence: https://github.com/ItsNotAILABS/Auro14B/tree/b8f97833e32bbd0ac9a72010e5ef01446093a2c5/sovereign-512m
Public roadmap PR: https://github.com/ItsNotAILABS/Auro14B/pull/105
