# Inky Operator
A pipeline is often used to build, test, and publish some artifact into an environment. But how does this model work with GitOps?


# Use Case

Most of the research indicates that people are doing some form of GitFu as the terminal step in their CI process.  This requires a checkout, manipulation of the gitops repo and commits.  The most robust tool I've found is the [gitops-cli](https://search.gocenter.io/github.com/rhd-gitops-example/services)

Opinions vary on these points:
* Auto-merge vs opening a MR
* MonoRepo vs UniRepo for applications (unrelated?)
* Having a repo per environment? per app? per organization?
* Having multiple branches

Looking at the gitops-cli tool again after the research, and I think it has the correct overall approach.  I understand the subcommands a bit more.  One concern I have is that it does bulk copy/overwrite of the configuration. 

My idea was to externalize all configuration to the service repo (for "local" deploys).  You could then reference them via GH url @ commit.  The image spec would be another variable.  In my mind, I really assuming inky would update these two lines.  That would drastically curtail merge conflicts by isolating the changes.   This is all based on the assumption that inky is maintaining a multi-application monorepo.

But, that is arguably a tough opinion for someone to take.  I personally see the value in it (my current client needs that basically).  But for the POC the default overwrite is easier to grok (and is already implemented).

So, for the sake of argument, lets assume our operator is just a wrapper around the existing gitops-cli code.  What value does the wrapper provide:
* Decoupling git access everyone
   * Developers would likely have access to modify the pipeline if not have full edit access to the namespace doing the 
   * Config sprawl of Git credentials everywhere
* Promotion Auditing
   * The git log could be consistently updated in parsable way 
* Rollback?
* I think RBAC is a really big win here.  


 I think best-case inky can manage the following 3 use-cases:

* automatically merge.  YOLO baby
* open an MR.  I think inky can handle one MR per application, latest one wins.  
* n+1.  This would be an automatic merge AND an MR. The use case I was imagining was automatic to STAGE then an MR for PROD.  The tricky part would be if the MR is closed, you would want STAGE to be rolled back..


# Concerns / Risks:

If we do have these custom promotion CRDs - what is our expectation of management of them?  Is it just one-per-app that is updated each time?

For example - could we point a webhook at inky, and have it update the status of CRDs? 


# References

* [GitOps Service Promote](https://search.gocenter.io/github.com/rhd-gitops-example/services)  This is likely going to be what kam/odo uses for this promotion concept.  We should align closely to this.
   * They are assuming one-repo per environment, multi-apps per repo use case.  Although they also support 
   * The distinction between remote and local is good terminology.
* [Reddit Article](https://www.reddit.com/r/kubernetes/comments/imgqoj/gitops_the_bad_and_the_ugly/)
   * Only a few folks have actually done it.  The multi-repo per app pattern is called out as an anti-pattern.
   * A key tendency is towards auto-merging CD (duh) vs gating
* [Tekton Example](https://github.com/rhd-gitops-example/services/blob/master/tekton-example/README.md)
   * More examples of how the services command would work
   * Our initial POC should probably 
* [Operator Utils](https://github.com/redhat-cop/operator-utils)