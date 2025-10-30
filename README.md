# Self-Hosted GitHub Actions Runner Setup

## Overview

This repository documents the setup of a self-hosted GitHub Actions runner on my local PC, along with a test pipeline to verify its functionality.

**Steps:** 

1. Create a new GitHub repository.

2. Navigate to Settings → Actions → Runners.

3. Follow GitHub’s commands to download, configure, and connect the runner.

4. Verify you have successful connection.

5. Create and execute a test workflow using the self-hosted runner.

## Challenges & Solutions
**Challenge**: The runner failed to register initially due to expired permission token.	

**Solution**: Regenerated a new token from GitHub repository settings and reconfigured the runner.


## Security Considerations

- Ensured the runner only has temporary session access (runner stops when not needed).

- Used least privilege principle — runner only tied to this repo.

## What I’d Do Differently in Production

Use EC2 instance or Kubernetes pod for better isolation.

Add monitoring and logging with tools.
