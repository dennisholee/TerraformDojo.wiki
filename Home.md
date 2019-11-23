# Terraform Dojo

## Running Terraform on GCP

Initialize Terraform
```bash
docker run -v $(pwd):/app -w /app hashicorp/terraform:0.12.0 init
```

Apply Terraform
```bash
docker run -v $(pwd):/app -w /app hashicorp/terraform:0.12.0 apply --auto-approve
```

### Setup service accounts

Grant permission to create service account keys
```sh
gcloud projects add-iam-policy-binding {project} --member user:{user} --role roles/iam.serviceAccountKeyAdmin

gcloud projects add-iam-policy-binding {project} --member serviceAccount:{user} --role roles/editor
```

### Initialize terraform.
```sh
terraform init
```

### Reference variables from other modules

Declare resource, which in this case is a google cloud subnetwork in `module/amodule/vpc.tf`
```terraform
resource "google_compute_subnetwork" "my-vpc-internal" {
  name   = "${var.var_vpc_internal-name}"
  region = "${var.var_vpc_internal-region}"
  ip_cidr_range = "${var.var_vpc_internal-ip_range}"
  network = "${google_compute_network.my-vpc.self_link}"
  private_ip_google_access = "${var.var_vpc_internal-private_google_access}"
}
```

Export the subnetwork as an output of the module `module/amodule/output.tf`
```terraform
output "my-vpc-internal" {
  value = google_compute_subnetwork.my-vpc-internal.self_link
}
```

Declare the variable in the `main.tf` under the dependent module
```terraform
module "bmodule" {
  source  = "./modules/internal"

  my-vpc-internal = "${module.vpc.my-vpc-internal}"
}
```

Declare the assigned variable also in the dependent module's `module/bmodule/variables.tf` file
```terraform
variable my-vpc-internal = {}
```

To reference the variable in `module/bmodule/compute.tf` file
```terraform
resource "google_compute_instance" "appserver" {
  name = "primary-application-server"
  zone = "europe-west2-a"
  machine_type = "f1-micro"

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-9"
    }
  }

  network_interface {
    subnetwork = "${var.my-vpc-internal}"                            
  }

  service_account {
    scopes = ["cloud-platform"]
  }
}
``` 

#### Error

Error: storage.NewClient() failed: dialing: google: could not find default credentials. See https://developers.google.com/accounts/docs/application-default-credentials for more information.

```sh
export GOOGLE_APPLICATION_CREDENTIALS=${TF_CREDS}
export GOOGLE_PROJECT=${TF_ADMIN}
```


# Useful Link
* [https://medium.com/slalom-technology/a-complete-gcp-environment-with-terraform-c087190366f0](https://medium.com/slalom-technology/a-complete-gcp-environment-with-terraform-c087190366f0)
