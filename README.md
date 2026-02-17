If you want to deploy Kubernetes apps with ArgoCD, you can use
plain YAML manifests, Kustomize, or Helm charts. But what if you
want to use ytt?

This requires adding and registering a "configuration management
plugin" (CMP) to ArgoCD. The ytt documentations explain how to
do it, but as of February 2026, they give a technique which
unfortunately doesn't work anymore, because ArgoCD changed how
these plugins must be deployed.

This is a very basic proof of concept to deploy an application
with ArgoCD using ytt. To try it, you'll need to adjust the
repository path in the application.yaml file (I might tweak it
to point to this gist in the future if that helps).

Here is how it works - at least, how I understand it works:
- before "syncing" our app (=applying the YAML), ArgoCD needs
  to generate that YAML (from charts or whatever) using a "tool"
- this runs in the `argocd-repo-server` deployment (which I'll
  note "ARS" in short)
- in our Application CR, we tell ArgoCD to use the `ytt-v1.0` plugin
- this means that ArgoCD (specifically, ARS) will connect
  to `/home/argocd/cmp-server/plugins/ytt-v1.0.sock`, expecting
  to find at that location a gRPC server speaking a particular protocol
- that gRPC server will run in a sidecar container in ARS
- that sidecar will mount that directory (so that it can create the
  socket there)
- that gRPC server runs thanks to a helper, `argocd-cmp-server`,
  that uses a config file

So, our shell script will:
- create the aforementioned config file in a ConfigMap
- patch the ARS Deployment to add the sidecar

And that should be it!
