# Core Docs
This doc aims to give a conceptual overview of Sentential.

## Where In Development?
In the development flow, Sentential sits squarely in the post-development / pre-deployment phase. At this point of the development process you have probably finished writing your code, unit tests, and have poked and prodded at it. It is also highly likely that you have used your developer credentials with your software to interact with AWS services via your software.

This phase leaves a large gap of unknowns between "it works on my machine" and "it works in Lambda". What is in this gap?
1. Dependencies
2. Permissions
3. Environment Variables
4. Secrets

Sentential provides a methodology to handle all of these concerns in a language agnostic manner.

## The Artifact
Our artifact will be a docker image and to a degree an AWS Policy Document. The image play with locally is called the "current working image". The policy document isn't quite considered an artifact, because the policy may change while the deployed image may remain the same, but in terms of getting to deployment, they are rather inseparable.

## Special Sauce
Sentential allows you to emulate lambdas locally as they will be run in AWS. This is a par-baked functionality provided by AWS, Sentential puts some conventions in to get it fully baked.

When we deploy a lambda locally with Sentential, we not only launch a container with the lambda runtime interface emulator, but we also launch said container with like-for-like...
1. Dependencies (via Dockerfile)
2. Permissions (via Federation or Assume Role) 
3. Environment Variables (via SSM)
4. Secrets (via SSM)

This means that when we deploy a lambda locally we will be verifying that all operational considerations that may be different in AWS from local will be ironed out _prior_ to even publishing the image to AWS let alone deploying it.

# Dependencies
Sentential doesn't implement anything special to handle dependencies. This is more a boon provided by container image based lambdas over the traditional `.zip` layer approach. Sentential completely drops the `.zip` based approach from it's consideration. Simply build whatever dependencies you need into your container via the standard `Dockerfile` approach.

# Environment & Secrets
Sentential strongly conventionalizes the concept of keeping secrets and even applications state outside of the repository. It provides strong mechanisms to document and enforce what configurations and secrets are necessary to deploy the application, but the values are stored in AWS SSM.

There is a strong convention implemented around how secrets and environment variables are injected into your lambda at runtime. Instead of using language specific libraries to access SSM at runtime and provide said information at through various means, Senetential injects a binary and lambda execution wrapper which is called when a lambda "warms up". This injects all pertinent secrets and config into the lambda's environment.

# Permissions
Within every Sentential project there is a `policy.json` file. This file is templated. The templated values come from Sententials Ontology which contains access to your environment variables as well as knowledge about the current caller and AWS account. At deploy time this policy document is templated and applied to your lambda. The resultant credentials available to either your local or your AWS lambda will be identical in access.

# Development Flow
## High Level
```mermaid
flowchart LR;
    Build-->Deploy-->Verify-->Build
```
## Granular

```mermaid
flowchart LR
    subgraph Fix
    edit_policy[edit policy.json]
    modify_envs[sntl envs]
    end

    subgraph Verify
    sntl_invoke[sntl invoke local]
    sntl_logs[sntl logs local]
    sntl_invoke --> sntl_logs --> sntl_invoke
    end

    subgraph Deploy
    sntl_deploy[sntl deploy local]
    end
    
    subgraph Build
    sntl_build[sntl build]
    end
    
    Build --> Deploy --> Verify --> Fix
    Fix --> Verify
    Verify --> Build
```

# Deployment Flow
## High Level
```mermaid
flowchart LR;
    Build --> Publish --> Deploy--> Verify
```
## Granular

```mermaid
flowchart LR
    subgraph Verify
    sntl_invoke[sntl invoke aws]
    sntl_logs[sntl logs aws]
    sntl_invoke --> sntl_logs --> sntl_invoke
    end

    subgraph Deploy
    sntl_deploy[sntl deploy aws]
    end

    subgraph Publish
    sntl_publish[sntl publish]
    end
    
    subgraph Build
    sntl_build[sntl build]
    end
    
    Build --> Publish --> Deploy --> Verify
```