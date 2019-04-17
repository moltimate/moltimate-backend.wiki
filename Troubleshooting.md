# Troubleshooting
While working with google cloud, we ran into several errors which seemed bizarre and mysterious. Here is a list of strange errors and how to solve them

## Cloud deployment fails mysteriously with no logs
This may be caused by the memory settings in your `app.yaml`. Google cloud only gives instances on app engine ~0.5GB of RAM by default. This happens to be not enough to run a java spring boot server. The way to solve this is to go into the `main/appengine/app.yaml` file and change the memory setting. The code to do so will look like this:

```
resources:
    memory_gb: 8
```

## Random 502 Errors on GCP instance
Sometimes you might send a request and have it take a while only to find that you eventually receive a 502 (bad gateway) error. This happens when GCP restarts your server. We found that this happens, once again, if you don't have enough memory in your instance. In practice, we've found that the requirement of 8GB of RAM stops this from happening. 