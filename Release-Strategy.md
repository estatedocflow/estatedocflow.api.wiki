Hotfix Strategy Documentation
Introduction

This document outlines the hotfix strategy workflow for our software application, which is packaged into Docker containers and operated within an Azure Kubernetes Service (AKS) cluster. The Docker images are stored in Azure Container Registry (ACR).

Environment Overview
Dev: Development Environment
Jint: Integration Testing Environment
UAT1: User Acceptance Testing Environment (Prod alike)
UAT2: User Acceptance Testing Environment second environemt (New Developments) ? I think here we dont deploy hotfixes or?
PREPROD: Prepoduction Environment
PROD: Production Environment
Workflow
1. Development:
Developers create a new branch from master branch hotfix/RE-x-1.0.1 (x number of the Jira ticket in Retailn dashboard )
their code changes in hotfix branch.
After merging the changes into the master branch, a new Docker image version is created and uploaded to ACR, e.g., app:1.0.1.
2. Testing (Preprod Environment) - only for urgent tickets? what is with jint / uat and cat testing => TDB with the dev team
A new tag is created and assigned a new number, e.g., Tag 1.0.1.
The Docker image app:1.0.1 is deployed from the ACR to the Preprod environment, now referred to as Release 1.0.1.
Extensive tests are conducted. Once validated successfully, the version is marked as "internally tested."
3. Release Storage - ?:
The "internally tested" marked release 1.0.1 is stored in ACR, ready for delivery to the UAT1  environment.
4. User Acceptance Testing (UAT1 Environment): 
The stored release 1.0.1 is deployed from the ACR to the UAT1 environment for User Acceptance Testing.
Final tests and validations are conducted.
5. Creation of Further Releases:
The branch  hotfix/RE-x-1.0.1 is merge back in the dev branch
In parallel to the testing phase, developers work on additional features and bug fixes in the Dev environment.
After completing the development and initial tests, a further release is created, and the process repeats.
Example
Release 1.0.1:

Ticket management:

A new task is opened in the Retail dashboard related to an opened incident P1
Development:
Hofix A was developed and merged into the master branch - from here we are on prod => TBD with dev team
Docker image app:1.0.1-main was created and uploaded to ACR - from here we are on prod => TBD with dev team
User Acceptance Testing:
Creation of Release1.0.1 and deployment of Docker image app:1.0.1 to the UAT1 environment. - if we create a merge into main it will go to prod => TBD with dev team
Successful tests lead to marking Release 1.0.1 as "tested." => TBD with dev team
Release Storage:
Marking of Release 1.0.1 as "tested" and storage in ACR - not possible becouse each env. has its own acr => TBD with dev team
Creation of Further Releases:
Hotfix is merged back to dev branch.
Development of Feature A and Bugfix B, initiation of Release 1.2.0 and deployment to the Jint environment for testing.
Release Notes

Release 1.0.1:
New Hotfix
Hotfix A: Link to the US and Incident

Release 1.2.0

New Features:
Feature A: Link to the US
Bugfix B: Link to the US
Backend Release Strategy Overview

![git releaseflow overview drawio](https://github.com/estatedocflow/estatedocflow.api/assets/169077100/e55c5917-580e-4058-843b-69f3b0daa7a6)
