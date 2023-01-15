# Core Docs
This doc aims to give a conceptual overview of Sentential.

## Where In Development?
In the development flow, Sentential sits squarely in the post-development / pre-deployment phase. At this point of the development process you have probably finished writing your code, unit tests, and have poked and prodded at it. It is also highly likely that you have used your developer credentials with your software to interact with AWS services via your software.

This phase leaves a large gap of unknowns between "it works on my machine" and "it works in Lambda". What is in this gap?
1. Dependencies
2. Permissions
3. Environment Variables
4. Secrets

Sentential provides a methodology to handle all of these concerns in a language agnostic manner and the ability to truly verify it's AWS integrated behaviors before leaving our dev machine.

### Verification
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

### Deployment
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

## The Artifact
Our artifact will be a docker image and to a degree an AWS Policy Document. The image you work with locally is surprisingly called the "current working image". The policy document isn't quite considered an artifact to the same degree, because the policy may change while the deployed image may remain the same, but in terms of getting to deployment, they are rather inseparable.

What's interesting about Lambda vs other container orchestration approaches is the shift in mentality surrounding what you are launching into. With Kube you might be selecting your container permissions from a canned set of roles available in the cluster. In serverless land, you simply write a policy allowing the least permissions for your particular situation. `policy.json` is a useful file during PR's to quickly assess how much damage this project _can_ do.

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
Sentential strongly conventionalizes the concept of keeping secrets and even application configuration outside of source control. It provides strong mechanisms to document and enforce what configurations and secrets are necessary to deploy the application, but the values are stored in AWS SSM as opposed to some split of files and secret stores.

There is also a strong convention implemented around how secrets and environment variables are injected into your lambda at runtime. Instead of using language specific libraries to access SSM at runtime and provide said information at through various means, Senetential injects a binary and lambda execution wrapper which is called when a lambda "warms up". This injects all pertinent secrets and config into the lambda's environment.

# Permissions
Within every Sentential project there is a `policy.json` file. This file is templated. The templated values come from Sententials Ontology which contains access to your environment variables as well as knowledge about the current caller and AWS account. At deploy time this policy document is templated and applied to your lambda. The resultant credentials available to either your local or your AWS lambda will be identical in access.

By default `policy.json` contains access grants to allow the lambda to be invoked, as well as to allow it to pull it's own enviroment/secrets from ssm.

# Partitions
> :warning: This section describes a key configuration for Sentential which is camping on the environment variable `PARTITION`. I say "camping" because `PARTITION` is a really useful environment variable for a lot of different applications. We will be changing this in the near future to something more wise like `SNTL_ENV`.

Every Sentential project partitions it's state based on two fundamental keys. The `PARTITION` and the name of the repository. All resources including policies, roles, lambdas and SSM parameters are namespaced accordingly. By default, Sentential sets your `PARTITION` to equal your AWS user ID. Though it may make sense for you to apply a more readable/meaningful `PARTITION` name as default to your `~/.bashrc` or respective `rc` file.

This convention is largely how you will manage deployment environments like `prod`, `qa`, `ci` etc. When a developer operates in their default `PARTITION` they should not have cloud state conflicts with other developers. The process of interacting with a singleton namespace such as `prod` is as simple as prepending your commands with `PARTITION=prod sntl`. Access control to such partitions can be handled via IAM conditions, or one simply have seperate accounts for such partitions.

There is nothing special about `PARTITIONS`, they simply change the root namespace you are operating in. A development team can therefor share the state of a current branch, for example, by deploying to `PARTITION=$(git rev-parse HEAD)`. The possibilities are rather wide, and undoubtedly as Sentential is developed, more usage patterns will be codified. 

# Templated Files
See [0. Initialize Project](https://github.com/wheegee/sentential/wiki/0.-Initialize-Project)
