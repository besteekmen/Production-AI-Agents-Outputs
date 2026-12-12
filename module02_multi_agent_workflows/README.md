# Module 2 — Multi-Agent Media Workflows

This module explores how to build media generation agents that manage GPU resources, generate multiple image options, evaluate outputs using a separate judge, and enforce generation budgets through code.

## Topics

- Environment preparation for media generation
- Creating a media agent with PydanticAI
- Agent-controlled GPU Endpoints and Jobs
- Batch generation of keyframe options
- Structured image evaluation
- Judge consistency and reference-based evaluation
- Budget-constrained review-and-retry workflows
- GPU resource cleanup and cost management

## Homework

| Notebook | Questions |
|---|---|
| [GPU Tools](homework/03-gpu-tools.ipynb) | Q1–Q3 |
| [Judge Loop](homework/04-judge-loop.ipynb) | Q4–Q6 |

### Results

| Question | Experiment | Result |
|---|---|---|
| Q1 | Endpoint agent tool calls | 3 |
| Q2 | Number of generated keyframe options | 4 |
| Q3 | Estimated cost per generated image | $0.0307 |
| Q4 | PASS verdicts with a shortened brief | 2/3 |
| Q5 | Judge agreement with reference verdicts | 15/15 |
| Q6 | Image reviews with a one-batch limit | 2 |

### GPU Tools — Endpoint and Job Experiments

The agent generated an illustration of a red bicycle for a birthday card using Sana on a spot NVIDIA H100.

The Endpoint experiment demonstrated three tool calls:

1. `start_endpoint`
2. `generate_image`
3. `stop_endpoint`

![Generated birthday card keyframe](homework/out/quickstart/qwen_20261212-134815_cvl.png)

The Job experiment generated four keyframe options in a single GPU Job.

| Measurement | Result |
|---|---:|
| Observed Job completion time | 213.7 s |
| Generated images | 4 |
| Reference H100 spot price | $2.07/hour |
| Estimated Job cost | $0.1229 |
| Estimated cost per image | $0.0307 |

Cost estimates are based on the observed runtime and the homework's reference hourly rate, not actual billing records.

#### Generated keyframe options

| Option 1 | Option 2 |
|---|---|
| ![Option 1](homework/out/jobs/images-20261212-140333/image-0.png) | ![Option 2](homework/out/jobs/images-20261212-140333/image-1.png) |
| **Option 3** | **Option 4** |
| ![Option 3](homework/out/jobs/images-20261212-140333/image-2.png) | ![Option 4](homework/out/jobs/images-20261212-140333/image-3.png) |

[Experiment metrics](homework/out/jobs/images-20261212-140333/metrics.json) · [Generation request](homework/out/jobs/images-20261212-140333/request.json)

### Image Judge — Evaluation and Consistency

The image judge was pinned to `zai-org/GLM-5.3-Flash` through Nebius Token Factory.

Shortening the brief resulted in two PASS verdicts across three reference images. Restoring the original brief and evaluating each image five times resulted in 15/15 matches with the reference verdicts.

This demonstrates consistency on the provided test cases, rather than general image evaluation accuracy.

### Review-and-Retry Loop

The generation budget was restricted to one batch using `Card(max_batches=1)`.

Both keyframe options received RETRY verdicts. The agent attempted to regenerate them using the judge's feedback, but the batch limit prevented further generation.

No video was produced because neither keyframe received a PASS.

The image and video generation tools in this experiment replayed recorded fixtures. The agent and judge used real LLM API calls.

## Key Takeaways

- GPU startup and model loading contribute significantly to generation costs.
- Generating multiple options in one Job distributes fixed startup costs across more assets.
- Explicit, visually verifiable constraints influence judge decisions.
- Pinning a judge model avoids introducing another model through fallback behaviour.
- Generation budgets and approval gates should be enforced in code, not solely through agent instructions.
- Resource cleanup is essential, including after unsuccessful executions.

## Resource Management

- The Sana Endpoint was stopped and deleted.
- The GPU Job completed successfully.
- Generated assets and metrics were saved locally.
- Temporary Object Storage files were removed.
- No GPU resources remained running after the experiments.

## Lecture Notes

Lecture notes and additional exercises will be added as I continue working through the module.

## References

- [Official Module 2 materials](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/tree/main/02-multi-agent-media-workflows)
- [PydanticAI](https://ai.pydantic.dev/)
- [Nebius Token Factory](https://tokenfactory.nebius.com/)
- [Nebius Serverless AI](https://docs.nebius.com/serverless)