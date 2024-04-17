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