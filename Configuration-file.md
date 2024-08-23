The configuration file is the main input of the benchmark runner. Please refer to the [default_config.json](https://github.com/thomsonreuters/classy_bench/blob/main/src/classy_bench/default_config.json) to see an example of what this should look like.

# Benchmark config

On a high level, the configuration file should list all the pipelines that should be run.

```
{
    "pipeline_list": [
        <each-pipeline-in-the-benchmark>
    ]
}
```

## Pipeline Config

For each pipeline, the following keys should be present:
- `name`: The name of the pipeline. This is use for reporting purpose.
- `s3_input_data_uri`: (Optional) The S3 URI of the location of the input data (i.e. train.csv, dev.csv, test.csv).
- `s3_model_uri`: (Optional) The S3 URI of the location to save the model artifacts.
- `pipeline_type`: Which supported pipeline to use. If `custom_code_location` is provided, this shouldn't be used. Supported pipeline types are: "`biencoder`", "`bm25`", "`class_tfidf`", "`crossencoder`", "`doc_tfidf`", "`roberta`", "`t5`"
- `custom_code_location`: (Optional) The path to the custom code to use for the pipeline. See Custom Config from more info
- `preprocessing`: The configuration for the preprocessing step. See [Processing Config](#processing-config) for more details.
- `training`: The configuration for the training step.
- `evaluation`: The configuration for the evaluation step. See [Processing Config](#processing-config) for more details.
- `metrics_file_names`: The names of the cvs files containing the metrics to show in the benchmark report.

### Processing Config

The "preprocessing and "evaluation" steps of the pipeline are considered "processing" steps. Therefore their configurations have the same format. 

    Args:
        framework: The framework to use for the task. Optional, if not
        provided, it is inferred from the instance type.
        instance_type: The type of EC2 instance to use for the task.
        instance_count: The number of instances to use for the task.
        max_runtime_in_hours: The maximum runtime in hours for the task.
        parameters: The parameters to pass to the task script.
        processor_kwargs: Any other kwargs argument that the processor accepts.


The following key should be provided:

- `framework`: which framework to use in the processing step. Available frameworks: `SKLearn`, `HuggingFace`. See docs for [Scikit Learn Processor](https://sagemaker.readthedocs.io/en/stable/frameworks/sklearn/sagemaker.sklearn.html#scikit-learn-processor) and [HuggingFace Processor](https://sagemaker.readthedocs.io/en/stable/frameworks/huggingface/sagemaker.huggingface.html#hugging-face-processor) for more info. If not provided, it is inferred from the instance type.
- `instance_type`: The type of EC2 instance to use for the task. See [Sagemaker docs](https://aws.amazon.com/sagemaker/pricing/) for the available instance types.
- `instance_count`: The number of instances to use for the task.
- `max_runtime_in_hours`: The maximum runtime in hours for the task.
- `parameters`: The parameters to pass to the task script. These will be passed as CLI arguments.
- `processor_kwargs`: Any other kwargs argument that the processor accepts (e.g. role, tags, etc).