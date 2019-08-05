# Terraform Dojo

Grant permission to create service account keys
```sh
gcloud projects add-iam-policy-binding {project} --member user:{user} --role roles/iam.serviceAccountKeyAdmin

gcloud projects add-iam-policy-binding {project} --member serviceAccount:{user} --role roles/editor
```

### Initialize terraform.
```sh
terraform init
```

#### Error

Error: storage.NewClient() failed: dialing: google: could not find default credentials. See https://developers.google.com/accounts/docs/application-default-credentials for more information.

```sh
export GOOGLE_APPLICATION_CREDENTIALS=${TF_CREDS}
export GOOGLE_PROJECT=${TF_ADMIN}
```


# Useful Link
* [https://medium.com/slalom-technology/a-complete-gcp-environment-with-terraform-c087190366f0](https://medium.com/slalom-technology/a-complete-gcp-environment-with-terraform-c087190366f0)
