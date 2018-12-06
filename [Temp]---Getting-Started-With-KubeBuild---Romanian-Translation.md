# Configurare KubeBuild

## Prerequisite
Pentru a folosii KubeBuild, aveti nevoie de urmatoarele componente:
* Un cluster de Kubernetes, versiunea minima 1.10. Poate sa ruleze intr-un cloud public sau privat (on-premise)
* Sa puteti accesa cluster-ul de kubernetes de pe computerul local, folosit in timpul configurarii KubeBuild
* Sa aveti instalat pe computerul local:
  * Kubectl - versiunea compatibila cu clusterul la care va conectati
  * Helm - Ultima versiune
* (Optional) Pentru stocarea de artefacte aveti nevoie de un AWS S3 Bucket, sau [Minio](https://www.minio.io) instalat (pe clusterul de Kubernets, sau pe un server care poate fi accesat de serviciile KubeBuild care vor rula pe clusterul de Kubernetes)

## Optional
Configurati un AWS S3 Bucket sau Minio pentru stocarea artefactelor. Daca nu aveti nevoie de artefacte puteti trece mai departe. Puteti folosi scriptul de mai jos pentru configuarea unui Bucket S3

```
#!/usr/bin/env bash
ME=$(basename "$0")
usage()
{
  echo "Usage: $ME [bucket_name] [region]" >&2
  exit 1
}
mybucket=$1
if [ -z "$mybucket" ]; then usage; fi
region=$2
if [ -z "$region" ]; then usage; fi
cat > /tmp/policy.json <<EOF
{
   "Version":"2012-10-17",
   "Statement":[
      {
         "Effect":"Allow",
         "Action":[
            "s3:PutObject",
            "s3:GetObject"
         ],
         "Resource":"arn:aws:s3:::$mybucket/*"
      }
   ]
}
EOF
aws s3 mb s3://$mybucket --region $region
aws iam create-user --user-name $mybucket-user
aws iam put-user-policy --user-name $mybucket-user --policy-name $mybucket-policy \
 --policy-document file:///tmp/policy.json
aws iam create-access-key --user-name $mybucket-user > access-key.json
rm /tmp/policy.json
cat access-key.json
```
Modificati permisiunile pentru a putea executa scriptul:

```chmod +x s3create.sh```

Rulati scriptul, inlocuind _#bucket-name_ si _region_

```./s3create.sh #bucket-name region```

## Instalati Agentul KubeBuild pe Clusterul de Kubernets

1. Descarcati pe computerul dumneavoastra fisier de configurare pentru KubeBuild, din interfata de configurare KubeBuild (Img Step 2), modificand placeholderele **REPLACE_WITH** cu valorile corespunzatoare. Daca nu ati setat S3 sau Minio pentru stocare de Artefacte, le puteti lasa cu valorile implicite.

![Step 2](https://github.com/kubebuild/docs.kubebuild.com/blob/master/static/favicon/Step2.png)

2. Initializati Helm pe cluster si configurati RBAC pentru tiller executand de pe computerul dumneavoastra urmatoarea comanda:
!Asigurativa ca kubectl se conecteaza la clusterul de kubernetes care urmeaza sa fie integrat cu KubeBuild 

``` 
kubectl create -f \ 
  https://raw.githubusercontent.com/kubebuild/docs.kubebuild.com/master/kubernetes/helm-rbac.yaml

helm init --service-account tiller
```

3. Instalare Agent:
* Descarcati KubeBuild Helm Repository:

```
helm repo add kb https://raw.githubusercontent.com/kubebuild/charts/master/
```

* In directorul unde aveti fisierul `values.yaml` definit la pasul 1, rulati comanda afisata in interfata web:

![Step 3](https://github.com/kubebuild/docs.kubebuild.com/blob/master/static/favicon/Step3.png)

## Optional - Invitati alti membrii ai echipei in organizatia creata pe KubeBuild. Puteti da **Skip** sa treceti mai departe.

## Configurati un Pipeline
1. Generati o pereche de chei publice / private pentru a va putea conecta la git

```
ssh-keygen -b 4096 -C kubebuild -f $(PWD)/kubebuild
```

2. Encodati cheia privata `kubebuild` base64 pentru a putea fi importata ca **Secret Kubernetes**

```
cat kubebuild | base64

```

3. Descarcati fisierul de configurare pentru secret si adaugati cheia encodata base64
![Step 4](https://github.com/kubebuild/docs.kubebuild.com/blob/master/static/favicon/Step4.png)

4. Generati secretul:

```
kubectl apply -f gitsecret.yaml
```

6. Creati Pipeline-ul conform exemplului urmator. Specificati **Clone with SSH** URL si branch-ul default. In cazul in care aveti deja configurat in repository fisierul `.kubebuild.yaml`, Kubebuild va incarca automat pasii pe care trebuie sa ii ruleze. Puteti gasi un exemplu de fisier [aici:](https://github.com/cloud-hero/go-test/blob/master/.kubebuild.yaml) precum si in documentatia KubeBuild - [link aici](https://docs.kubebuild.com)
![Step 6](https://github.com/kubebuild/docs.kubebuild.com/blob/master/static/favicon/Step6.png)


7. Configurarea Webhook-ului pentru Git
* Copiati endpoint-ul generat in interfata web:
![Step 7](https://github.com/kubebuild/docs.kubebuild.com/blob/master/static/favicon/Step7_.png)
* Adaugati webhook-ul respectiv in contul dvs. de git
![Step 8](https://github.com/kubebuild/docs.kubebuild.com/blob/master/static/favicon/Step8.png)
![Step 9](https://github.com/kubebuild/docs.kubebuild.com/blob/master/static/favicon/Step9.png)