Subject: Revised thesis — response to round-2 feedback

Hi Anatoly,

Thank you for your detailed feedback. I have revised the thesis in response to all six remaining points and am resubmitting it for your review.

[Revised thesis PDF](https://github.com/Gilzuk/relaynet2/blob/8734afb5e1421188237fe06fcc7c258ec6ab2a43/thesis/main.pdf)

Below are the corrections, with quotations from the revised PDF. Page references use the printed thesis numbering.

1. **Actual canonical configurations — §4.3.3, Table 4.2, pp. 42–43.**  
   The table and accompanying text specify the architectures, training channels, scaling, sample counts, epochs, optimizer settings, checkpoint selection and evaluation budgets corresponding to the reported runs. For example: “All are trained for 100 epochs on BPSK ±1 over real AWGN” (p. 42). Uncertainties are stated explicitly: “The canonical checkpoints, per-epoch losses and historical library versions are absent from the archived record.” (p. 43). The same paragraph identifies the unrecorded training RNG states.

2. **Comparable SNR penalties — Table 6.7, p. 82; Appendix 9.6, pp. 115–116.**  
   The corrected rule requires that “every initialization is held to the targets MLSE reaches.” A missed target “is marked as a lower bound rather than dropped” (p. 115). The failing QPSK Mamba-2 initialization now has a penalty >+9.11 dB; its best-of-three entry is +5.83 dB, with spread >3.28 dB. Rankings, initialization spreads and minimum-size conclusions were rechecked. The caption cautions that “the ordering of the three sequence architectures should not be read as resolved.” Minimum-size conclusions concern tested configurations, “not mathematical lower bounds on architecture size” (§5.4, p. 56).

3. **Matched-decoding scope — §5.5.1, p. 57.**  
   The text explicitly states: “The Mamba-coded relay of the unweighted study was not rerun with matched metrics, so every statement below concerns the two MLP read-outs.” Conclusions therefore refer specifically to the evaluated hard and soft MLP variants.

4. **Formal problem and normalization — §4.1.5, pp. 33–34.**  
   The local relay map is separated from block normalization, with the explicit qualification that “each transmitted symbol can depend on the entire block” (p. 33). The loss discussion now distinguishes “The empirical hard-decision error count is piecewise constant in the relay parameters” from “Expected BER can instead be differentiable after averaging over noise” (p. 34).

5. **Corrected comparisons presented as principal results.**  
   The coded discussion begins with “Matched Decoder Metrics: The Principal Coded Comparison” (§5.5.1, p. 56). The main complexity table states: “MLSE arithmetic is that of the exactly factorized detector, with the implemented joint trellis in brackets.” (Table 6.8, p. 85). Table 6.9 directly reports factorized counts of 16, 64 and 256 multiplications at three, five and seven taps, against 208 for the relay (p. 87). The unweighted and joint-trellis comparisons remain shorter diagnostic discussions.

6. **Scope and presentation inconsistencies.**  
   Remark 4.1 clarifies that “Past-only local processing was evaluated only through the two simplified Mamba relays” (p. 32). Section 4.4 qualifies the shared window with “but not a common context” and explains the six-versus-eleven-sample dependence (p. 45). The architecture descriptions explicitly identify “a simplified Mamba” and “a simplified Mamba-2” and describe their departures from the reference implementations (§4.2.1, pp. 38–39).

   Figure 6.5 now states: “at 10 pilots the difference is not resolved (0.0545 ± 0.0108 against the MLP’s 0.0486)” (p. 79). Section 4.3.4 identifies the “immutable repository snapshot 80b4545adcc6” (p. 44). Chapter 5’s running headers now read “Chapter 5. Core Experiments.”

The subsequent review also corrected signed-rank tie handling using integer error-count differences and reconciled the VAE description with its implementation: “at inference it decodes the encoder’s latent mean, so its output is deterministic” (p. 11).

Additional training replications are reported separately in §7.1.4: “Differences between trained models do not by themselves invalidate the original measurements, which remain unchanged.” (p. 89). Classical controls match across the four archived hosted replications, while learned results vary. These runs do not establish exact historical replay or show that all differences arise solely from changed seeds. Missing historical RNG/checkpoints and unsaved coded-rerun classifier weights remain disclosed limitations.

The numerical verifier checked 892 reported values without inconsistencies. Both repositories now contain the revised version, alongside the detailed response, reproduction instructions, execution scripts, logs, available checkpoints and comparison JSON files. The broader full-experiment plan has not been executed end to end.

Separately, the document has 120 numbered body pages and 136 physical pages including front and back matter. Could you please confirm that this counting convention satisfies the faculty’s submission requirement?

Thank you again for your careful review and guidance.

Best,  
Gil
