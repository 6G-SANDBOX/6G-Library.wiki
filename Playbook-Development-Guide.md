We strongly advise to start development from a copy of `.dummy_component/`, reading the insightful comments and modifying the playbook as you desire. We also suggest leaving the `.tnlcm/` files to the end, as you will discover during development if you need more or less variables from the experimenter.

This guide contemplates 2 families of deployments:
- Based on a VM Deployment
- Based on a Helm Chart (depends on a previously deployed OneKE)
Any playbook can be structured as you wish, but we do believe most components can start from one of these aproaches

# Based on a VM Deployment
These components can be structured in 4 different stages. These staged are separated with [Ansible plays](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html) to improve logical segmentation and gain readability, but as you may realize, if two consecutive stages have the same hosts (localhost) there is no need to add new ones.
Remember these are just suggested stages, your component deployment might not fit into these and you can add and remove whichever you want.

## STAGE 1: Apply IaC to deploy the component
These stage includes all pre-deployment tasks as well as the actual deployment. Usual steps include
- Importing task file `.global/cac/load_variables.yaml`: As 

## STAGE 2: Prepare to access the component

## STAGE 3: Apply CaC to prepare the component

## STAGE 4: Publish execution results


# Based on a Helm Chart
