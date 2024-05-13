# Hotfix Strategy Documentation
## Introduction

This document outlines the hotfix strategy workflow for our software application.

## Environment Overview
Dev: Development Environment
UAT: User Acceptance Testing Environment (Prod alike)
PROD: Production Environment
## Workflow
### 1. Development:
Developers create a new branch from dev branch (x number of the Github ticket in project dashboard), and open a Pull Request to dev branch.
### 2. Testing (UAT Environment):
When you push, the branch will release in UAT where extensive tests are conducted. Once validated successfully, the version is marked as "internally tested."
### 3. Release:
The "internally tested" ready for delivery to the Prod environment and the Pull Request will release in main branch.

![git releaseflow overview drawio](https://github.com/estatedocflow/estatedocflow.api/assets/169077100/e55c5917-580e-4058-843b-69f3b0daa7a6)
