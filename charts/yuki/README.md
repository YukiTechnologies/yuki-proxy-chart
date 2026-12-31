# Yuki Proxy Helm Chart

Helm chart for deploying [Yuki Application Proxy]. It runs the Go proxy (go-yuki-proxies) only; ClientProxy is not supported.

## Prerequisites

-  Kubernetes 1.30+
-  Helm 3.0+

## Installation

To install the chart with the release name `yuki/proxy`:

| Parameter                             |         Description          | Required |      Default       |
|:--------------------------------------|:----------------------------:|---------:|:------------------:|
| `app.container.env.PROXY_HOST`        |     Your Snowflake host      |      yes |        none        |
| `app.container.env.REDIS_HOST`        |          Redis host          |      yes |        none        |
| `proxyApiKey.value`                   | API key from the Yuki app (creates Secret `yuki-proxy-api-key`) | no | none |
| `app.name`                            |     The name for the app     |       no |     yuki-proxy     |
| `hpa.enabled`                         |      Service HPA config      |       no |        true        |
| `ingress.enabled`                     |        Ingress config        |       no |        true        |
| `ingress.name`                        |         Ingress name         |       no | yuki-proxy-ingress |
| `ingress.annotations`                 |   Your ingress annotations   |       no |        none        |
| `ingress.className`                   |   Your ingress class name    |       no |        none        |
| `serviceAccount.roleARN`              | AWS role with secret access  |       no |        none        |
| `serviceAccount.serviceAccountName`   |  The name SA secret access   |       no |    yuki-proxy-sa   |


```bash
helm repo add yuki https://yukitechnologies.github.io/yuki-proxy-chart
helm install yuki-proxy yuki/proxy -f values.yaml
```

Put the API key from the Yuki app in your `values.yaml`, so every later upgrade keeps it:

```yaml
proxyApiKey:
  value: <API key>
```

To keep the API key out of Helm, leave `proxyApiKey.value` empty and create the Secret yourself
(or sync it from your vault), with the key under `api-key`:

```bash
kubectl create secret generic yuki-proxy-api-key --from-literal=api-key=<API key>
```

Pick one of the two. Helm can't take over a Secret you created yourself: to move to `proxyApiKey.value`,
delete that Secret first. The same holds the other way: the chart keeps the Secret it made from
`proxyApiKey.value`, so to hand it to an External Secrets operator, clear the value and delete that Secret first.

To rotate, generate a new key in the Yuki app (the previous key keeps working), then:

- Key in `proxyApiKey.value`: put the new key in your values and `helm upgrade`.
- Your own Secret: update it, then `kubectl rollout restart deployment/<app.name>`.

Wait for `kubectl rollout status deployment/<app.name>` to succeed, then revoke the previous key in the
Yuki app.

## Access to AWS secrets using SA

For k8s services be able to access AWS secrets, two things should happen:
 - Setup following AWS resources ( ./self_hosted_config/SA_for_secret_access/script.sh maybe help ):
    - Make sure that your EKS cluster have OIDC enabled
    - Create AWS policy with tag based access to AWS secrets, e.g. ./self_hosted_config/SA_for_secret_access/secrets-access-policy.json
    - Create AWS role with trust for OIDC of the cluster, e.g ./self_hosted_config/SA_for_secret_access/trust.json
    - Attach policy to role
 - Create SA on a cluster level - managed by this chart if .serviceAccount.serviceAccountName was defined in values.yaml
