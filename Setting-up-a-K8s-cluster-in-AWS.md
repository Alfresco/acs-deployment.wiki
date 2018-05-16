This example will show how to set up a k8s cluster in AWS using [kops](https://github.com/kubernetes/kops).

### Prerequisites
* AWS account with sufficient permissions
* AWS CLI
* [kops](https://github.com/kubernetes/kops)
* kubectl

### Installation
* Create S3 bucket that will store the state of the cluster - _bucket-name_.
```
export KOPS_STATE_STORE="s3://bucket-name"
```

* Select the name of the cluster and create an AWS hosted zone - _cluster-name_.
```
export KOPS_NAME="cluster-name"
```

* Generate SSH key pair for a bastion:
```
ssh-keygen -t rsa -b 4096 -C "bastion"
```

* Create a cluster. Please note all the options and modify at your needs:
```
kops create cluster \
  --ssh-public-key bastion_key.pub \
  --name $KOPS_NAME \
  --state $KOPS_STATE_STORE \
  --node-count 3 \
  --zones eu-west-1a \
  --master-zones eu-west-1a \
  --cloud aws \
  --node-size m4.xlarge \
  --master-size t2.medium \
  -v 10 \
  --kubernetes-version "1.10.2" \
  --bastion \
  --topology private \
  --networking weave \
  --yes
```

* (Optional) Edit worker nodes configuration to include spot price:
```
kops edit ig nodes
```

Include the following into the config:
```
spec:
  maxPrice: "0.07"
```

* (Optional) Enable required admission controllers, for example Pod Security Policy, see [these instructions](Apply-PSP).

* Update the cluster
```
kops update cluster --yes
kops rolling-update cluster --yes
```

### Cleanup

Run cleanup command:
```
kops delete cluster --name cluster-name --yes
```