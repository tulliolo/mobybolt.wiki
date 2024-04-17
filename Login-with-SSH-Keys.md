One of the best options to secure the sensitive SSH login is to disable passwords altogether and require an SSH key certificate. Only someone with physical possession of the private certificate key can log in.

# Generate SSH Keys on Windows

Follow this guide [Configure “No Password SSH Keys Authentication” with PuTTY on Linux Servers](https://www.tecmint.com/ssh-passwordless-login-with-putty/)

You have now generated three new files. Keep them safe!

- `MobyBolt-Private-Key.ppk`
- `MobyBolt-Public-Key`
- `authorized-Keys.txt`

You also copied the content of `authorized-Keys.txt` into the file `~/.ssh/authorized_keys` on your MobyBolt PC and changed the directory’s permissions to `700`.

After specifying your private key file in the PuTTY configuration, you’re all set.

# Generate SSH Keys on MacOS or Linux

- In the terminal on your regular computer, check if keys already exist:
  
  ```
  $ ls -la ~/.ssh/*.pub
  ```

- If files are listed, your public key should be named something like `id_dsa.pub`, `id_ecdsa.pub`, `id_ed25519.pub` or `id_rsa.pub`. If one of these files already exists, skip the next step.

- If none of those files exist, or you get a `No such file or directory error`, create a new public / private key pair:
  
  ```
  $ ssh-keygen -t rsa -b 4096
  ```

  When you’re prompted to `Enter a file in which to save the key`, press `Enter` to use the default file location. Optionally, for maximum security, use `password [A]` to protect your key.

- The public key now needs to be copied to the MobyBolt PC. Use the command `ssh-copy-id`, which stores your public key on the remote machine (and creates files and directories, if needed). You will be prompted for your SSH login password once.

  ```
  $ ssh-copy-id admin@raspibolt.local
  ```

  💡 If you are on MacOS and encounter an error, you might need install `ssh-copy-id` first by running the following command on your Mac’s command line:
 
  ```
  $ brew install ssh-copy-id
  ```