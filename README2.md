tf -chdir=eks/ init

terraform -chdir=eks force-unlock fe8f52cf-cf51-9ac2-7659-b6256e0e54e0

terraform -chdir=eks/ plan -var-file=dev.tfvars

terraform -chdir=eks/ apply -auto-approve -var-file=dev.tfvars

aws   eks   update-kubeconfig    --name dev-thinksys-eks-cluster  --region  us-east-2
