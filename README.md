# Infra-Contabo

Plataforma do cluster **contabo** (ambiente pessoal), via GitOps. Aqui ficam os componentes de infraestrutura; os apps
(Assessoria-Educacional) ficam nos repos deles e só consomem o que a plataforma oferece.

```
argocd/install/            # bootstrap do Argo CD (v3.1.0, server.insecure: HTTPS terminado antes do cluster)
argocd/infra-project.yaml  # AppProject "infra": único com acesso a kube-system e recursos de cluster
apps/                      # uma Application por componente
components/sealed-secrets/ # controller do Sealed Secrets (0.40.0, versão fixa)
components/cert-manager-issuers/ # ClusterIssuers letsencrypt-prod (HTTP-01) e letsencrypt-dns (DNS-01 Cloudflare, curinga)
components/<tema>/<componente>/ # serviços de plataforma agrupados por namespace temático (ex.: database/redis)
```

Regras:
- Um componente de plataforma tem **uma** Application, e ela mora aqui. Dois donos para o mesmo recurso brigam.
- Versões fixas nos manifestos; atualizar de propósito, nunca seguir `stable`/`latest`.
- Apps não têm permissão em `kube-system` nem recursos de cluster (projetos próprios, sem `clusterResourceWhitelist`).
- Serviços de plataforma ficam num namespace por **tema** (ex.: `database`), não um por componente; a pasta
  `components/<tema>/` espelha o namespace. Componentes de terceiros mantêm o namespace de costume (`argocd`,
  `kube-system`, `cert-manager`, `ingress-nginx`).
- Sempre `kubectl --context contabo ...` em comandos que alteram algo: o kubeconfig é compartilhado entre terminais.

## Migração do Sealed Secrets (hoje gerenciado pelo repo Assessoria-Educacional) para este repo

Objetivo: trocar o dono da Application **sem recriar o controller**. Se o controller for removido, a chave privada some e
todo SealedSecret do cluster fica ilegível.

1. **Backup da chave privada** (cofre, nunca no git):
   `kubectl --context contabo get secret -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > sealed-secrets-key-contabo.yaml`
2. **Acesso ao repo:** deploy key SSH só leitura para `Infra-Contabo` e Secret no Argo
   (`kubectl --context contabo create secret generic repo-infra-contabo -n argocd --from-literal=type=git --from-literal=url=git@github.com:GuilhermeSilveira93/Infra-Contabo.git --from-file=sshPrivateKey=<chave>` e label `argocd.argoproj.io/secret-type=repository`).
3. Commit e push deste repo na `main`.
4. **Largar a Application antiga sem apagar o que ela criou:**
   `kubectl --context contabo delete application sealed-secrets -n argocd --cascade=orphan`
5. **Assumir:** `kubectl --context contabo apply -f argocd/infra-project.yaml -f apps/sealed-secrets-app.yaml`
   e conferir `kubectl --context contabo get application -n argocd` → `sealed-secrets` Synced/Healthy,
   com o pod do controller sem reinício (`AGE` inalterado).
6. **Limpar o Assessoria-Educacional:** remover `k8s/argocd/{install,sealed-secrets,sealed-secrets-app.yaml,infra-project.yaml}`; o projeto `educa` já não tem
   acesso a `kube-system`.


## Estado atual (migração concluída em 2026-10-16)

- A Application `sealed-secrets` é mantida por este repo (projeto `infra`); o controller não foi recriado
  (mesmo pod, chave `sealed-secrets-keyhnvm9` intacta) e os SealedSecrets de `educa` seguem decifrando.
- O Assessoria-Educacional perdeu `k8s/argocd/install`, `sealed-secrets/`, `sealed-secrets-app.yaml` e `infra-project.yaml`;
  ficou só o projeto e a Application `educa`.
- O Argo CD continua instalado por `kubectl --context contabo apply -k argocd/install --server-side` (bootstrap manual, sem Application).
- Backup da chave privada do controller: fora do git (`sealed-secrets-key-contabo.yaml`, guardar em cofre).

## Emissores de certificado (cert-manager-issuers)

O cert-manager (v1.15.3) segue instalado à parte; este repo mantém só os ClusterIssuers.

- `letsencrypt-prod`: HTTP-01, um certificado por host.
- `letsencrypt-dns`: DNS-01 na Cloudflare, para curinga (`*.dominio`). Zonas atendidas: `valtork.com.br`.
  O token (`cloudflare-api-token`, namespace `cert-manager`) tem DNS:Edit + Zone:Read só nessas zonas.
  Zona nova: incluir no token na Cloudflare.

Trocar o token (Roll na Cloudflare) e selar de novo:

```bash
read -rs CF_TOKEN && kubectl --context contabo create secret generic cloudflare-api-token -n cert-manager \
  --from-literal=api-token="$CF_TOKEN" --dry-run=client -o yaml \
| kubeseal --context contabo --controller-namespace kube-system --controller-name sealed-secrets-controller \
    --format yaml > components/cert-manager-issuers/cloudflare-api-token.yaml; unset CF_TOKEN
```

O projeto `infra` e as Applications de `apps/` são aplicados à mão:
`kubectl --context contabo apply -f argocd/infra-project.yaml -f apps/`.

## Namespace `database` (tema dados)

- **Postgres** (`postgres-0`, PVC `postgres-pvc` 10Gi): criado à mão, ainda fora do Argo e deste repo.
  Só interno (`postgres-service`, ClusterIP, desde 2026-11-27; antes era LoadBalancer no IP público do nó).
  Apps: `postgres-service.database.svc.cluster.local:5432`. Da máquina local:
  `kubectl --context contabo port-forward -n database svc/postgres-service 5432:5432`.

Usuário `gui` (usado pelos apps e para acesso manual): a senha é aleatória e fica só nos secrets dos apps. Para ver:

```bash
kubectl --context contabo get secret humanitas-backend-secret -n educa \
  -o jsonpath='{.data.DATABASE_URL}' | base64 -d | sed -E 's/.*[?&]password=([^&]*).*/\1/'; echo
```

Conectar (com o port-forward acima rodando): host `localhost`, porta `5432`, usuário `gui`, banco `educa_db` ou `mecanica`.
- **Redis** (`components/database/redis`, Application `redis`): cache compartilhado, `redis://redis.database.svc.cluster.local:6379`.
  Sem disco nem senha; LRU com 192 MB para todos os apps juntos.

O namespace em si não é gerenciado pelo Argo (já existia com o Postgres): apagar uma Application não pode levá-lo junto.

Para um app usar o Redis:
- prefixo próprio em todas as chaves (ex.: `mecanica:cache:`), nunca `FLUSHDB`/`FLUSHALL`;
- tolerar o Redis fora do ar (só deixa de usar cache);
- acrescentar o namespace do app em `components/database/redis/networkpolicy.yaml`.
