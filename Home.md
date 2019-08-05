# Terraform Dojo

Grant permission to create service account keys
```sh
gcloud projects add-iam-policy-binding {project} --member user:{user} --role roles/iam.serviceAccountKeyAdmin
```

Initialize terraform.
```sh
terraform init
```

# Useful Link
* [https://medium.com/slalom-technology/a-complete-gcp-environment-with-terraform-c087190366f0](https://medium.com/slalom-technology/a-complete-gcp-environment-with-terraform-c087190366f0)
