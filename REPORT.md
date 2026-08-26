apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: frontend-cert
  namespace: istio-system
spec:
  secretName: frontend-cert-tls
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  commonName: do14.orlovchik.ru
  dnsNames:
    - do14.orlovchik.ru
