We strongly advise to start development from a copy of `.dummy_component/`, reading the insightful comments and modifying the playbook as you desire. We also suggest leaving the `.tnlcm/` files to the end, as you will discover during development if you need more or less variables from the experimenter.

This guide contemplates 2 families of deployments:
- Based on a VM Deployment
- Based on a Helm Chart (depends on a previously deployed OneKE)
Any playbook can be structured as you wish, but we do believe most components can start from one of these approaches

# Based on a VM Deployment
These components can be structured in 4 different stages. These staged are separated with [Ansible plays](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html) to improve logical segmentation and gain readability, but as you may realize, if two consecutive stages have the same hosts (localhost) there is no need to add new ones.
Remember these are just suggested stages, your component deployment might not fit into these and you can add and remove whichever you want.

You can complete any STAGE with your own task files. Just drop them at `{{ component_type }}/code/{{ site_hypervisor }}/cac/` and import them from the main playbook. In components with a lot of custom files, we suggest including subdirectories such as `01_pre` (for preparation and deployment stages), `02_install` (for configuration stages) and `03_post` (for result publishing stages). These subdirectory names are "legacy" from previous stages of the 6G-Library so you can freely use other names.

## STAGE 1: Apply IaC to deploy the component
These stage includes all pre-deployment tasks as well as the actual deployment. Usual steps include
- Importing task file `.global/cac/load_variables.yaml`: Import variables as hostvars into the playbook. Previously mentioned at the landing page [EXTRA section](https://github.com/6G-SANDBOX/6G-Library/wiki#extra)
- Importing task file `.global/cac/terraform_workdir.yaml`: Prepares directory `.terraform` in the Jenkins workspace, which will serve as the Terraform workspace. Sets the [.tfstate backend as S3](https://developer.hashicorp.com/terraform/language/settings/backends/s3) (MinIO) and downloads the manifests of previous components.
- Importing task file `.global/cac/terraform_apply.yaml`: Prepares the corresponding [terraform manifests](https://registry.terraform.io/providers/OpenNebula/opennebula/latest/docs/resources/virtual_machine), applies the `terraform apply` command and stops execution in case something went wrong.

Components that use variables inherited from other component outputs require extra complexity. The intended way to import outputs (e.g. the IP in the default network of component `vm_kvm-ubuntu`) is as follows:
```yaml
    - name: Retrieve terraform outputs
      ansible.builtin.shell:
      args:
        chdir: "{{ workspace }}/.terraform/"
        cmd: "set -o pipefail && terraform output --json | jq 'with_entries(.value |= .value)'"
        executable: /bin/bash
      register: terraform_outputs
      changed_when: false
    - name: Set Terraform outputs as playbook facts
      ansible.builtin.set_fact:
        bastion_ip: "{{ (terraform_outputs.stdout | from_json)['vm_kvm-ubuntu-ip'][site_networks_id.default | string] }}"
```
To have a clean playbook, try to move these segments to custom task files.

## STAGE 2: Prepare to access the component
Stage with steps between the component deployment and its configuration.

## STAGE 3: Apply CaC to prepare the component

## STAGE 4: Publish execution results


# Based on a Helm Chart
