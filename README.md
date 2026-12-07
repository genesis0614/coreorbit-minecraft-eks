# CoreOrbit: EKS 기반 Minecraft 플랫폼

Terraform으로 AWS 네트워크와 EKS 클러스터를 만들고, Amazon EFS를 공유 저장소로 사용하는 Minecraft 서버 두 대와 BungeeCord 프록시, ELK 로그 분석 스택을 Kubernetes에 배포하는 프로젝트입니다.
실제 AWS 배포 전에는 계정 권한, 리전, 비용, 네트워크 및 아래의 LoadBalancer 검토사항을 확인하세요.

## 주요 구성

- **인프라**: Terraform 모듈로 VPC, 서브넷, IGW, NAT Gateway, 라우팅 테이블, EKS 및 관리형 노드 그룹 생성
- **게임 서비스**: Minecraft서버 2대와 BungeeCord Helm 차트
- **공유 저장소**: Amazon EFS CSI Driver, StorageClass, PVC
- **로그 분석**: Filebeat → Logstash → Elasticsearch → Kibana
- **모니터링**: Prometheus → Grafana → Slack

## 자동 검사 (GitHub Actions)

`main` 브랜치에 push하거나 `main`을 대상으로 PR을 만들면 Terraform 설정을
검증하고, BungeeCord Helm 차트와 p2·p3의 일반 YAML 파일 문법을 검사합니다.
검사 결과는 GitHub의 Actions 탭에서 확인할 수 있습니다.
AWS에 접속하거나 `terraform plan` 또는 `terraform apply`를 실행하지 않으며,
YAML 문법 검사는 Kubernetes에서 정상 배포되는지까지 확인하지는 않습니다.

## 아키텍처 개요
![설명](assets/architecture-v3.png)

<br>

## 저장소 구조

```text
.
├── p1-infra-base/
│   ├── infra/            # Terraform root module과 변수
│   └── modules/
│       ├── network/      # VPC, subnet, IGW, NAT, routes
│       └── eks/          # AWS EKS, IAM, node group, addons
├── p2-game-server/       # AWS EBS, AWS EFS, Minecraft YAML, BungeeCord Helm chart
├── p3-log-analysis-ELK/  # Elasticsearch, Filebeat, Logstash, Kibana
└── p4-monitoring/        # Prometheus, Grafana, Slack
```

<br>

## 사전 준비

### 1. 도구와 계정

- AWS 계정과 필요한 IAM 권한, AWS CLI
- Terraform
- Helm
- `kubectl`
- `eksctl`
- AWS 프로필을 설정합니다.
    ```bash
    aws configure
    ```
- 배포할 계정과 리전을 확인합니다. 아래와 같은 정보가 뜨면 성공입니다.
    ```bash
    aws sts get-caller-identity
    {
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/your-iam-user"
    }
    ```

### 2. EKS를 위한 키페어
```text
- Terraform의 EKS 관리형 노드 그룹은 `키페어`가 필요합니다. 
- AWS console에서 EKS 배포와 동일한 리전을 선택합니다.
- EC2 항목을 선택하고, `키페어`를 생성합니다.
- 다운로드한 개인 키 파일은 안전한 로컬 위치에 보관합니다.
```

<br>

## 배포 흐름 단계

```text
step1. 네트워크, EKS 배포
step2. EFS Storage 설정
step3. EBS Storage 설정
step4. 게임서버 및 BungeeCord 배포
step5. ELK 로그 분석
step6. Prometheus, Grafana, Slack 연동
extra1. Kibana 데이터 시각화 및 dashboard 설정
```
<br>

## step1. 네트워크, EKS 배포

### 1. 테라폼 변수 설정
`p1-infra-base/infra/terraform.tfvars`의 필수 변수값은 모두 설정해야 합니다. 
- 네트워크
    ```text
    - region
    - VPC CIDR
    - 2개의 public subnet CIDR · AZ suffix · 이름
    - 2개의 private subnet CIDR · AZ suffix · 이름
    - NAT용 public subnet key
    ```
- EKS
    ```text
    - cluster name/version
    - node group name
    - instance type
    - desired/min/max 개수
    - node volume 크기
    ```
- EKS : `node_key_name`에는 앞서 생성했던 `키페어`이름을 입력합니다.
    ```hcl
    node_key_name = "<AWS에 등록한 키페어 이름>"
    ```

### 2. terraform으로 네트워크 및 EKS 생성
`p1-infra-base/infra`의 root module이 `modules/network`와 `modules/eks`를 함께 호출합니다. 따라서 Terraform 적용 한 번으로 기본 네트워크 인프라 및 EKS를 생성합니다.

- `terraform plan`에서 생성될 리소스를 확인합니다. 의도치 않은 리소스나, 잘못된 변수가 있을 경우, 진행하지 말고 변수와 state를 확인하세요.
    ```bash
    cd p1-infra-base/infra
    terraform init
    terraform validate
    terraform plan
    ```

- `terraform apply`로 AWS 리소스를 생성합니다. 모든 리소스 생성까지 약 10분의 시간이 소요됩니다.
    ```bash
    terraform apply
    ```

### 3. 결과 확인하기
- Terraform이 출력한 클러스터 이름과 `terraform.tfvars`에 설정한 리전으로 kubeconfig를 갱신합니다. REGION의 경우, terraform.tfvars의 region 값으로 변경합니다.
    ```bash
    AWS_REGION="ap-northeast-2"
    CLUSTER_NAME=$(terraform output -raw cluster_name)
    cd ../..
    ```
    ```bash
    aws eks --region "$AWS_REGION" update-kubeconfig --name "$CLUSTER_NAME"
    ```

- 모든 노드가 `Ready`인지 확인합니다. 아래와 같은 결과가 나오면 정상적인 연결입니다.
    ```bash
    kubectl get nodes -o wide
    ```
    ```bash
    NAME                                               STATUS   ROLES    AGE   VERSION
    ip-192-168-1-100.ap-northeast-2.compute.internal   Ready    <none>   5m    v1.27
    ```

<br>

## step2. EFS Storage 설정

### 1. EFS CSI Driver의 IAM 서비스계정 및 드라이버

- EFS CSI Driver용 정책을 생성하고 ARN을 확인합니다.
    ```bash
    POLICY_ARN=$(aws iam create-policy \
        --policy-name AmazonEFSCSIPolicy \
        --policy-document file://p2-game-server/02-efs-csi-iam-policy.json \
        --query Policy.Arn \
        --output text)
    ```
- 기존 EKS의 OIDC와 IAM을 사용해, EFS CSI Controller 서비스계정을 연결합니다.
    ```bash
    eksctl create iamserviceaccount \
        --cluster "$CLUSTER_NAME" \
        --namespace kube-system \
        --name efs-csi-controller-sa \
        --attach-policy-arn "$POLICY_ARN" \
        --approve \
        --region "$AWS_REGION"
    ```

- Helm으로 CSI Driver를 설치합니다. 아래 `set image.repository` 예시는 ap-northeast-2 이미지 저장소입니다. 다른 리전이라면 해당 리전의 ECR repository 주소로 바꿉니다.
    ```bash
    helm repo add aws-efs-csi-driver https://kubernetes-sigs.github.io/aws-efs-csi-driver/
    helm repo update
    helm upgrade --install aws-efs-csi-driver aws-efs-csi-driver/aws-efs-csi-driver \
        --namespace kube-system \
        --set image.repository=602401143452.dkr.ecr.ap-northeast-2.amazonaws.com/eks/aws-efs-csi-driver \
        --set controller.serviceAccount.create=false \
        --set controller.serviceAccount.name=efs-csi-controller-sa
    ```

### 2. EFS를 위한 보안 그룹 생성

- AWS CLI로 EFS 리소스를 생성하기전, VPC ID와 CIDR을 조회합니다.
    ```bash
    VPC_ID=$(aws eks describe-cluster \
        --name "$CLUSTER_NAME" --region "$AWS_REGION" \
        --query 'cluster.resourcesVpcConfig.vpcId' --output text)
    
    VPC_CIDR=$(aws ec2 describe-vpcs \
        --vpc-ids "$VPC_ID" --region "$AWS_REGION" \
        --query 'Vpcs[0].CidrBlock' --output text)
    ```

- NFS TCP 2049를 허용하는 EFS 보안 그룹을 만듭니다.
    ```bash
    EFS_SG_ID=$(aws ec2 create-security-group \
        --group-name coreorbit-efs-sg \
        --description "EFS mount target access from the EKS VPC" \
        --vpc-id "$VPC_ID" --region "$AWS_REGION" \
        --query GroupId --output text)

    aws ec2 authorize-security-group-ingress \
        --group-id "$EFS_SG_ID" --protocol tcp --port 2049 \
        --cidr "$VPC_CIDR" --region "$AWS_REGION"
    ```

### 3. EFS 생성

- EFS를 만들고 `FileSystemId`를 기록합니다.
    ```bash
    EFS_ID=$(aws efs create-file-system \
        --region "$AWS_REGION" \
        --performance-mode generalPurpose \
        --query FileSystemId --output text)
    aws efs wait file-system-available --file-system-id "$EFS_ID" --region "$AWS_REGION"
    echo "$EFS_ID"
    ```

### 4. mount targets, StorageClass 및 PVC 지정
- EKS 노드가 있는 private subnet과 AZ를 조회합니다.
    ```bash
    PRIVATE_SUBNET_AZ_A=$(aws ec2 describe-subnets \
        --filters "Name=vpc-id,Values=$VPC_ID" \
                "Name=availability-zone,Values=ap-northeast-2a" \
        --query 'Subnets[?MapPublicIpOnLaunch==`false`][0].SubnetId' \
        --output text --region "$AWS_REGION")

    PRIVATE_SUBNET_AZ_C=$(aws ec2 describe-subnets \
        --filters "Name=vpc-id,Values=$VPC_ID" \
                "Name=availability-zone,Values=ap-northeast-2c" \
        --query 'Subnets[?MapPublicIpOnLaunch==`false`][0].SubnetId' \
        --output text --region "$AWS_REGION")
    ```

-  **노드가 사용하는 각 AZ마다 하나씩** mount target을 생성합니다.
    ```bash
    aws efs create-mount-target --file-system-id "$EFS_ID" \
        --subnet-id "$PRIVATE_SUBNET_AZ_A" --security-groups "$EFS_SG_ID" --region "$AWS_REGION"
    aws efs create-mount-target --file-system-id "$EFS_ID" \
        --subnet-id "$PRIVATE_SUBNET_AZ_C" --security-groups "$EFS_SG_ID" --region "$AWS_REGION"
    ```

- **FilesystemID**를 직접 입력합니다. `p2-game-server/03-efs-storageclass.yaml`에서 `fileSystemId`를 항목을 수정합니다. EFS의 ID를 잊었을 경우, 아래의 명령어를 사용합니다.
<br>
    <img src="assets/efs/filesystemid-to-efs-storageclass-yaml.png" alt="efs-ID입력" width="400">
    ```bash
    echo "$EFS_ID"
    ```

### 5. EFS 연결 및 확인하기
- 서비스와 efs 스토리지를 연결합니다.
    ```bash
    kubectl apply -f p2-game-server/03-efs-storageclass.yaml
    kubectl apply -f p2-game-server/04-efs-pvc.yaml
    ```

-  eks 내부에서 리소스들이 생성되었는지 확인합니다. PVC가 `Bound`인지 확인합니다.
    ```bash
    kubectl get storageclass,pv,pvc
    kubectl get pods -n kube-system
    ```

- CSI Controller의 실제 Pod 이름을 확인한 뒤, 필요하면 로그를 봅니다.
    ```bash
    CSI_POD=$(kubectl get pods -n kube-system -o name | grep efs-csi-controller | head -n 1)
    kubectl logs "$CSI_POD" -n kube-system -c csi-provisioner --tail=20
    ```

<br>

## step3. EBS Storage 설정

### 1. EBS CSI 드라이버 준비
- 클러스터와 기존 드라이버를 확인합니다.
    ```bash
    aws sts get-caller-identity
    aws eks describe-cluster --name "$CLUSTER_NAME" --region "$AWS_REGION" \
        --query "cluster.identity.oidc.issuer" --output text
    aws eks list-addons --cluster-name "$CLUSTER_NAME" --region "$AWS_REGION"

    kubectl config current-context
    kubectl get csidriver
    kubectl get deployments,daemonsets -n kube-system
    ```

- 드라이버용 IAM 역할을 생성합니다. 
    ```bash
    ROLE_NAME="AmazonEKS_EBS_CSI_DriverRole"

    eksctl create iamserviceaccount \
        --name ebs-csi-controller-sa \
        --namespace kube-system \
        --cluster "$CLUSTER_NAME" \
        --region "$AWS_REGION" \
        --role-name "$ROLE_NAME" \
        --role-only \
        --attach-policy-arn arn:aws:iam::aws:policy/AmazonEBSCSIDriverPolicyV2 \
        --approve
    ```
### 2. EBS CSI 드라이버 설치 및 확인
- EBS CSI 드라이버를 설치합니다. ARN을 조회하고 Add-on을 설치합니다.
    ```bash
    ROLE_ARN=$(aws iam get-role \
        --role-name "$ROLE_NAME" \
        --query "Role.Arn" \
        --output text)
    echo "$ROLE_ARN"

    eksctl create addon \
        --name aws-ebs-csi-driver \
        --cluster "$CLUSTER_NAME" \
        --region "$AWS_REGION" \
        --service-account-role-arn "$ROLE_ARN"
    ```    

- EBS CSI 드라이버가 정상적으로 설치되었는지 확인합니다. 
    ```bash
    aws eks wait addon-active \
        --cluster-name "$CLUSTER_NAME" \
        --addon-name aws-ebs-csi-driver \
        --region "$AWS_REGION"

    aws eks describe-addon \
        --cluster-name "$CLUSTER_NAME" \
        --addon-name aws-ebs-csi-driver \
        --region "$AWS_REGION"

    kubectl get pods -n kube-system
    kubectl get csidriver    
    ```

### 3. EBS Storageclass와 pvc 적용 
- EBS Storageclass와 pvc를 적용합니다.
    ```bash
    kubectl apply -f p2-game-server/05-ebs-storageclass.yaml
    kubectl apply -f p2-game-server/06-ebs-pvc.yaml
    ```

<br>

## step4. 게임서버 및 BungeeCord 배포

### 1. Minecraft 서버 배포

- 두 Deployment가 같은 `efs-claim` PVC를 사용합니다.
    ```bash
    kubectl apply -f p2-game-server/07-minecraft-server-1.yaml
    kubectl apply -f p2-game-server/08-minecraft-server-2.yaml
    ```

- Pod가 `Running`인지, 서비스가 NodePort `30001`과 `30002`를 사용하는지 확인합니다.
    ```bash
    kubectl get pods,svc -n default -o wide
    ```

### 2. BungeeCord Helm 차트 배포

- Helm을 이용해 Bungeecord 차트를 배포합니다. `values.yaml`의 `lobby`와 `game` 주소가 각각 `minecraft-service-1:25565`, `minecraft-service-2:25565`를 가리키는지 확인합니다.
    ```bash
    helm lint p2-game-server/07-helm-bungeecord
    helm upgrade --install bungeecord p2-game-server/07-helm-bungeecord --namespace default
    ```

### 3. 확인하기
- 리소스가 정상적으로 배포되었는지 확인합니다.
    ```bash
    kubectl rollout status deployment/bungeecord -n default
    kubectl get pods,svc -n default
    ```



<br>

## step5. ELK 로그 분석
ELK 리소스는 `elk` namespace, Filebeat는 `default` namespace에 배포됩니다.

### 0. 사전준비

EKS와 


### 1. Elasticsearch

- 현재 manifest 순서대로 적용하고 StatefulSet이 준비됐는지 기다립니다.
    ```bash
    cd p3-log-analysis-ELK/01-elasticsearch    #저장소 루트에서 시작
    kubectl apply -f 01-elk-namespace.yaml
    kubectl apply -f 02-elasticsearch-configmap.yaml
    kubectl apply -f 03-elasticsearch-persistentvolume.yaml
    kubectl apply -f 04-elasticsearch-statefulset.yaml
    kubectl apply -f 05-elasticsearch-service.yaml
    kubectl rollout status statefulset/elasticsearch-node -n elk
    kubectl get pods,svc -n elk
    ```

### 2. Logstash

- `p3-log-analysis-ELK/02-logstash/01-logstash-configmap.yaml`에서 elasticsearch의 `ID`와 `비밀번호`는 테스트 목적성을 가지므로 암호화하지 않았습니다. 실제 서비스 상황에서는 주의해야합니다.
    ```bash
    cd ../02-logstash
    kubectl apply -f 01-logstash-configmap.yaml
    kubectl apply -f 02-logstash-deployment.yaml
    kubectl apply -f 03-logstash-service.yaml
    kubectl get pods,svc -n elk
    ```

### 3. Kibana

- Kibana ConfigMap의 `elasticsearch.hosts`와 Deployment의 `ELASTICSEARCH_HOSTS`가 같은 내부 Elasticsearch 주소를 사용하도록 맞춥니다.
    ```bash
    cd ../03-kibana
    kubectl apply -f 01-kibana-configmap.yaml
    kubectl apply -f 02-kibana-deployment.yaml
    kubectl apply -f 03-kibana-service.yaml
    kubectl get pods,svc -n elk
    cd ../..
    ```

### 4. Filebeat

- `01-filebeat-configmap.yaml`의 `setup.kibana`의 주소는 Filebeat에서 제공하는 대시보드를 Kibana에 미리 설치하기 위해 사용합니다. 
    ```bash
    cd ../04-filebeat
    kubectl apply -f 01-filebeat-configmap.yaml
    kubectl apply -f 02-filebeat-deployment.yaml
    kubectl get pods -n default
    ```

- filebeat pod 접속하여 로그 디렉토리로 진입합니다.

    <img src="assets/elk/image9.png" alt="" width="500">

    ```bash
    kubectl exec -it filebeat-646d78b64c-69shv -- bash
    vi /var/log/minecraft/latest.log
    ```

- 로그를 확인합니다. 

    <img src="assets/elk/image10.png" alt="" width="600">



### 5. ELK 배포 확인
- 배포한 ELK의 pod들을 확인합니다

    <img src="assets/elk/image6.png" alt="" width="600">

    ```bash
    kubectl get pods -n elk
    ```
- 배포한 ELK의 service들을 확인합니다.

    <img src="assets/elk/image7.png" alt="" width="1000">

    ```bash
    kubectl get svc -n elk
    ```

<br>

## step6. Prometheus, Grafana, Slack 연동

### 0. KMS 생성
- 주의 사항
    ```text
    - 두 키 모두 EKS와 같은 리전에서 생성합니다.
    - 대칭, 암호화 및 해독 용도로 생성합니다.
    ```

- AWS Console에서 KMS Key를 2개 생성합니다.

    <img src="assets/monitoring/create-kms-key.png" alt="" width="800">

- 각 KMS Key의 arn 주소를 기록해둡니다.

    <img src="assets/monitoring/check-kms-arn.png" alt="" width="600">

    ```text
    - <PROMETHEUS_KMS_KEY_ARN> : Prometheus 및 Alertmanager EBS 볼륨용
    - <GRAFANA_KMS_KEY_ARN> : Grafana EBS 볼륨용
    ```

- `kms-key-for-encryption-on-ebs.json`의 두 `Resource` 목록에서 각 placeholder를 위에서 기록한 실제 **키 ARN 전체**로 바꿉니다.

    <img src="assets/monitoring/change-json-to-kms-arn.png" alt="" width="400">

- 정책을 생성합니다.
    ```bash
    KMS_POLICY_ARN=$(aws iam create-policy \
        --policy-name KMS_Key_For_Encryption_On_EBS_Policy \
        --policy-document file://p4-monitoring/01-kms-and-prometheus/kms-key-for-encryption-on-ebs.json \
        --query 'Policy.Arn' --output text)
    echo "$KMS_POLICY_ARN"
    ```

- KMS 정책을 기존 EBS CSI 역할에 추가합니다.
    ```bash
    ROLE_NAME="AmazonEKS_EBS_CSI_DriverRole"
    aws iam attach-role-policy \
        --role-name "$ROLE_NAME" \
        --policy-arn "$KMS_POLICY_ARN"
    ```

### 1. Prometheus
- EKS에 모니터링을 위한 namespace를 생성합니다.
    
    <img src="assets/monitoring/create-namespace-for-prometheus.png" alt="" width="1000">

    ```bash
    kubectl create namespace prometheus
    kubectl get namespace prometheus
    ```

- Prometheus와 Alertmanager가 사용할 StorageClass를 생성합니다. 아래의 `<PROMETHEUS_KMS_KEY_ARN>`을 실제 키 ARN으로 바꾼 뒤 실행합니다. 

    <img src="assets/monitoring/prometheus-kms-placeholder.png" alt="" width="400">

    ```bash
    kubectl apply -f p4-monitoring/01-kms-and-prometheus/01-prometheus-storageclass.yaml
    kubectl get storageclass prometheus-sc
    ```

- Prometheus Helm 차트 저장소를 추가합니다.
    ```bash
    helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
    helm repo update
    helm repo list
    ```

- Helm으로 Prometheus를 배포합니다.
    ```bash
    helm upgrade --install prometheus prometheus-community/prometheus \
        --namespace prometheus \
        --set alertmanager.persistence.storageClass="prometheus-sc" \
        --set server.persistentVolume.storageClass="prometheus-sc"
    ```
- pod와 pvc를 확인합니다. PVC가 `Pending`이면 `kubectl describe pvc -n prometheus <PVC_NAME>`과 Pod 이벤트를 확인합니다. KMS 권한 외에도 스케줄링이나 스토리지 설정 등 여러 원인이 있을 수 있습니다.
    ```text
    kubectl get pods,pvc -n prometheus 
    ```

- Prometheus 서버에 로컬로 접속합니다. 명령 실행을 유지한 채 브라우저에서 `http://localhost:9090`을 엽니다.
    ```bash
    kubectl -n prometheus port-forward deploy/prometheus-server 9090:9090
    ```

### 2. Grafana 배포

- `01-grafana-storageclass.yaml`의 placeholder를 수정합니다. Grafana용 KMS Key의 ARN을 입력합니다.

    <img src="assets/monitoring/grafana-kms-placeholder.png" alt="" width="400">

- 아래의 명령어를 통해 storageclass와 pvc를 생성합니다.
    ```bash
    kubectl apply -f p4-monitoring/02-grafana/01-grafana-storageclass.yaml
    kubectl apply -f p4-monitoring/02-grafana/02-grafana-pvc.yaml
    ```

- 아래의 명령어를 통해 Grafana를 배포합니다.
    ```bash
    kubectl apply -f p4-monitoring/02-grafana/03-grafana-deployment.yaml
    kubectl apply -f p4-monitoring/02-grafana/04-grafana-service.yaml
    ```

- grafana로 접속하기 위한 주소를 확인합니다. 초기 id/pw는 admin/admin이며, grafana에 접속 후 반드시 비밀번호를 변경합니다.

    <img src="assets/monitoring/connect-grafana.png" alt="" width="600">

    ```bash
    kubectl get svc grafana
    ```

### 3. Grafana dashboard 설정

- data source를 지정합니다. 우리는 prometheus를 이용할 것입니다.

    <img src="assets/monitoring/grafana-data-source-setup1.png" alt="" width="100">
    <img src="assets/monitoring/grafana-data-source-setup2.png" alt="" width="600">

    ```text
    - URL 주소는 <서비스 이름>.<네임스페이스>.svc:<port> 형식입니다.
    - Save를 하고 난 뒤, test를 눌러 확인합니다.
    ```

- dashboard에 import 하기

    <img src="assets/monitoring/grafana-data-source-setup-import.png" alt="" width="200">
    <img src="assets/monitoring/grafana-import-setup.png" alt="" width="400">

    ```text
    - 여기서는 https://grafana.com/grafana/dashboards/11074 템플릿 dashboard를 사용할 것입니다. 
    - import의 ID로 11074를 입력합니다.
    - 이후, VictoriaMetrics 를 프로메테우스로 지정합니다.
    ```

### 4. Slack에서 알림받기
- Grafana가 slack에 알림을 보내기 위한 기본설정은 이 파트에서 간략하게만 기술합니다.
    ```text
    1. `https://api.slack.com/apps`에서 Create New APP을 생성합니다
    2. From Scrath을 선택하고, App Name과 Workspace를 설정합니다.
    3. Scopes 단계에서 chat:write와 같은 권한을 부여합니다.
    ```
- 생성이 완료되면, Features에서 Incoming Webhooks을 활성화 및 URL을 생성합니다.  

    <img src="assets/monitoring/webhook-to-slack1.png" alt="" width="300">
    <img src="assets/monitoring/webhook-to-slack4-new.png" alt="" width="300">

- Grafana에 Slack의 Webhook URL을 등록합니다.

    <img src="assets/monitoring/grafana-intput-slack-webhook.png" alt="" width="400">

- 알림 테스트

    <img src="assets/monitoring/grafana-intput-slack-webhook-for-test.png" alt="" width="600">

<br>

## extra1. Kibana 데이터 시각화 및 dashboard 설정

### 1. Kibana 설정 준비
- Kibana 접속을 확인합니다.

    <img src="assets/elk/image12.png" alt="" width="400">

- 인덱스 패턴을 생성합니다.

    <img src="assets/elk/image13.png" alt="" width="400">
    <img src="assets/elk/image14.png" alt="" width="400">

- 인덱스 패턴 생성 결과

    <img src="assets/elk/image15.png" alt="" width="400">

### 2. Data Table형 시각화 설정
- 데이터 시각화를 위한 설정에 들어갑니다.

    <img src="assets/elk/image18.png" alt="" width="400">

- 데이터 테이블을 생성합니다.

    <img src="assets/elk/image19.png" alt="" width="400">

- 로그 인덱스 패턴을 선택합니다. `minecraft-logs-*`형태입니다.

    <img src="assets/elk/image20.png" alt="" width="500">

- Metrics 설정

    <img src="assets/elk/image21.png" alt="" width="200">

    ```text
    가장 최근의 @timestamp를 표시합니다. 
    ```

- Buckets의 `splict Rows`설정을 통해, 데이터를 어떤 기준으로 나눌지 정합니다.

    <img src="assets/elk/image22-1.png" alt="" width="200">
    <img src="assets/elk/image22-2.png" alt="" width="200">
    <img src="assets/elk/image22-3.png" alt="" width="200">

    ```text
    message.keyword: 같은 로그 메세지끼리 묶습니다.
    index: 각 메세지 그룹을 인덱스별로 다시 나눕니다.
    tags.keyword: 각 인덱스 그룹을 태그별로 다시 나눕니다.
    ```

- 설정을 저장합니다.

    <img src="assets/elk/image24.png" alt="" width="600">


### 3. 수직막대형 시각화 설정

- 수직막대 형태 및 로그 인덱스 패턴을 선택합니다. `minecraft-logs-*`형태입니다.

    <img src="assets/elk/image25.png" alt="" width="400">
    <img src="assets/elk/image26.png" alt="" width="300">

- 로그의 Metrics 및 Buckets을 설정합니다.

    <img src="assets/elk/image27.png" alt="" width="400">

### 4. 생성확인

- 앞서 생성한 2개의 시각화를 확인합니다.

    <img src="assets/elk/image28.png" alt="" width="600">

### 5. 대시보드 생성
- 대시보드 생성을 선택합니다.

    <img src="assets/elk/image29.png" alt="" width="600">
    <img src="assets/elk/image30.png" alt="" width="600">

    ```text
    1. Create new dashboard를 선택합니다
    2. Add를 선택합니다.
    ```

- 2개의 시각화한 자료들을 추가한 후 배치합니다

   <img src="assets/elk/image30-1.png" alt="" width="600">


### 6. 완성된 대시보드 및 로그 확인

- 자동 새로고침 설정을 합니다,

   <img src="assets/elk/image31.png" alt="" width="400">

- 완성된 대시보드를 통해 각 요소별로 정확한 시각화를 확인합니다.

   <img src="assets/elk/image32.png" alt="" width="600">