The 6G-Library repository the includes all the necessary code and data to deploy and configure each component of a Trial Network.
Each component's metadata and code are used by both the TNLCM and the Jenkins of a Site.

Every directory represents an available component in the 6G Sandbox project, except the `.global/`, which includes general information to all components such as:
- `cac/`: Ansible task files importable from any component
- `iac/`: Terraform provider and backend files.
- `json_templates/`: JSON templates to perform a callback to the TNLCM after each deployment
- `pac/`: The Jenkinsfiles defining the pipelines available from the Jenkins

Learn how to develop your own 6G Sandbox components in the [Create-your-own-6G-Library-component](https://github.com/6G-SANDBOX/6G-Library/wiki/Create-your-own-6G-Library-component) guide.