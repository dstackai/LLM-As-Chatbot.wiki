This repository is a fork of [deep-diver/LLM-As-Chatbot](https://github.com/deep-diver/LLM-As-Chatbot).
The only difference from the original repo is the [`.dstack.yml`](https://github.com/dstackai/LLM-As-Chatbot/blob/main/.dstack.yml) file, which allows you to run LLM-As-Chatbot in your cloud account with a single command.
This file allows you to run LLM-As-Chatbot in your cloud with a single `dstack run` command, automatically provisioning cloud resources for you.

## 1. Install and set up `dstack`

```shell
pip install "dstack[aws,gcp,azure]" -U
dstack start
```

Once the server is up, make sure to log in and [create a project](https://dstack.ai/docs/guides/projects/) with your cloud credentials (AWS, GCP, or Azure). After creating the project, copy its  `dstack config` command and run it locally to configure the CLI to use this project.


## 2. Create a profile

Create a [`.dstack/profiles.yml`](https://dstack.ai/docs/guides/tasks/#profiles) file that points to the created project and describes the resources.

Example:

```yaml
profiles:
  - name: gcp
    project: gcp
    resources:
      memory: 48GB
      gpu:
        memory: 24GB
    default: true
```

## 3. Initialization

Run the `dstack init` command:

```shell
dstack init
```

## 4. Run the app in your cloud

Use the `dstack run` command:

```shell
dstack run . --build
```

This command will build the environment and run LLM-As-Chatbot in your cloud.

<img width="1728" alt="dstack-llm-as-chatbot-dstack-run" src="https://github.com/dstackai/LLM-As-Chatbot/assets/54148038/f257fbb3-f896-4ff3-a9ac-7d9b6266449a">

`dstack` will automatically forward the port to your local machine, providing secure and convenient access.

<img width="1728" alt="dstack-llm-as-chatbot-gradio-app" src="https://github.com/dstackai/LLM-As-Chatbot/assets/54148038/9ac770c8-df6b-420b-8a04-1bb2d118e651">

## More information

For more details on how `dstack` works, check out its [documentation](https://dstack.ai/docs/).