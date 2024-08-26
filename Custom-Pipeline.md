You can run the benchmark using your own pipeline!

You just need to [structure your scripts](#custom-scripts) in a certain format and [add your pipeline in the configuration](#custom-pipeline-config).

# Custom Scripts

You have **provide 3 scripts**, one for each steps: `preprocess.py`, `train.py` and `evaluate.py`. Each script should take some parameters that can be passed when running the script as CLI. Please see the [built-in model pipelines](https://github.com/thomsonreuters/classy_bench/tree/main/src/classy_bench/models) for script examples.

Required parameters for each script:
- `preprocess.py`: `--input_data_location`, `--output_data_location`, `--output_model_location`, `--output_report_location`
- `train.py`: `--input_data_location`, `--input_model_location`, `--output_data_location`, `--output_checkpoints_location`, `--output_model_artifacts_location`, `--output_dir_location`
- `evaluate.py`: `--input_data_location`, `--input_model_location`, `--output_data_location`, `--output_model_location`, `--output_report_location`


After you have the 3 scripts, you must create a `requirements.txt` with the extra dependencies that are needed to run the pipeline.

Finally, add the 3 scripts and the requirement file in the same local directory.

# Custom Pipeline Configs

Once you have the scripts and requirements ready, you have to add your pipeline to the config. You need to make sure to add `custom_code_location` to flag the pipeline as "custom" so that the built-in scripts are not invoked.

Please follow this example on how to create a config for a custom pipeline:

```json
{
    "name": "my-pipeline",
    "custom_code_location": "<path-to-your-scripts-directory>",
    "preprocessing": {
        "instanceType": "ml.m5.large",
        "instanceCount": 1,
        "parameters": {}
    },
    "training": {
        "instanceType": "ml.m5.xlarge",
        "instanceCount": 1,
        "parameters": {}
    },
    "evaluation": {
        "instanceType": "ml.m5.large",
        "instanceCount": 1,
        "parameters": {}
    },
    "metrics_file_names": [
        "metrics.csv"
    ]
}
```
