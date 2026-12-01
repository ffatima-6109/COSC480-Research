## Final Research Update - Week 10

For my final research analysis, I compared confidence-based deferral with expected random deferral using the same human workload and simulated human accuracy.

I also investigated when confidence-based deferral fails. My results showed that increasing Gaussian noise can cause the model to make incorrect predictions with high confidence. These predictions are not sent to humans because the model believes it is confident enough to make the decision itself.

At the highest noise level of 0.20, 13.51% of all test images were incorrectly classified without being deferred, even when using a simulated perfect human expert.

This shows that model confidence alone is not always enough to decide when human assistance is needed.

## Limitations

- Human accuracy is simulated rather than measured using actual human participants.
- Human error rates are assumed to remain constant across all noise levels.
- The research uses one dataset, one model architecture, and one type of image noise.

## Final Results

- random_deferral_comparison.png
- failure_case_analysis.png
- final_results.csv

The final analysis uses existing experimental results and does not require retraining the model.
