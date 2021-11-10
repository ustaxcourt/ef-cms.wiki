## General Notes

We are reattempting the [previous night's deployment](https://github.com/ustaxcourt/ef-cms/wiki/2021-11-8-(Monday)-Deployment) after importing the missing resources into the terraform state file. We investigated what happened the previous night, and we were unable to identify why the deploy step deleted and then failed to recreate the websocket mapping record during the deploy step. We also ran a terraform plan, and we felt confident enough that tonight's deploy would just refresh those items in state (not attempting to delete nor recreate them). 

### Bugfixes

- https://github.com/flexion/ef-cms/issues/9146

### Feature Stories

None

### Timeline 

- 00:01 - Retrying the previous deployment from failed [CircleCI Build](https://app.circleci.com/pipelines/github/ustaxcourt/ef-cms/2945/workflows/49d92d3b-7eff-4f8e-992b-348e7ab892cf)
- 00:13 - Web API - Terraform completes 🎉 
- 00:22 - Deploy step completes 🎉 
- 00:28 - Readonly Smoketests pass 🎉 
- 00:28 - Switch colors
- 00:31 - Disabled mapping records for `blue` custom domains east & west

Everything looks good

![sweet](https://media.giphy.com/media/F9hQLAVhWnL56/giphy.gif)