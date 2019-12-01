#### If you're using a new computer, or have never tried to clone the repository before, you will need to set up an SSH key in order to authenticate this action with gitlab.

![git_clone_no_SHA_key](uploads/dbd74980000ac642383044bff454ba5b/git_clone_no_SHA_key.PNG)

### 1) Navigate to your user settings page.

![gitlab_navigate_to_settings](uploads/6d5ba9a8990660262ea86a3cbf0b831b/gitlab_navigate_to_settings.PNG)

### 2) Find and navigate to your SSH Keys panel on the left-hand side.

![gitlab_ssh_keys_panel](uploads/1409105ea60cbb5342620615c37fa21f/gitlab_ssh_keys_panel.PNG)

### 3) From there, you can click the link for instructions on how to [generate one](https://gitlab.com/help/ssh/README#generating-a-new-ssh-key-pair) under **Add an SSH Key**.

![gitlab_add_ssh_key_interface](uploads/3f41eace5653726c88f9e45bd7369c99/gitlab_add_ssh_key_interface.PNG)

![gitlab_generate_new_ssh_key](uploads/4d470e62abcdd3262ff2dd6d3b6b774f/gitlab_generate_new_ssh_key.PNG)

### 4) After generating your SSH key, you can copy it to your clipboard from console by typing the command `cat ~/.ssh/id_ed25519.pub | clip`

### 5) And add your new key to your account via your SSH Keys panel.

![gitlab_add_ssh_key_02](uploads/9e0f302d871c719abdc7d364191a6f52/gitlab_add_ssh_key_02.PNG)

### 6) From here you have now added an SSH Key, and you can proceed with cloning the Workplace Futurists gitlab repository!

![gitlab_add_ssh_key_finished](uploads/c6de9a0ecc7c46223d6f6e26fb6ddaa2/gitlab_add_ssh_key_finished.PNG)