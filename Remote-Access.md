We connect to your MobyBolt PC by using the Secure Shell.

>## Table of contents
>- [Find your PC](#find-your-pc)
>- [Access with Secure Shell](#access-with-secure-shell)
>   * [Access with Secure Shell in Linux/MacOS](#access-with-secure-shell-in-linux-macos)
>   * [Access with Secure Shell in Windows](#access-with-secure-shell-in-windows)
>   * [Exit from Secure Shell](#exit-from-secure-shell)

# Find your PC

Your personal computer is starting and gets a new address from your home network. Give it a few minutes to come to life.

- On your regular computer, open the Terminal (also known as "command line"). Here are a few links with additional details how to do that for [Windows](https://www.computerhope.com/issues/chusedos.htm), [MacOS](https://macpaw.com/how-to/use-terminal-on-mac) and [Linux](https://www.howtogeek.com/140679/beginner-geek-how-to-start-using-the-linux-terminal/).

- Try to ping the MobyBolt PC using the hostname **`mobybolt.local`** you configured [above](https://github.com/tulliolo/mobybolt/wiki/operating-system#install-avahi). Press Ctrl-C to interrupt.

  >```ShellSession
  >$ ping mobybolt.local
  >> PING mobybolt.local (192.168.122.58) 56(84) bytes of data.
  >> 64 bytes from 192.168.122.58 (192.168.122.58): icmp_seq=1 ttl=64 time=88.1 ms
  >> 64 bytes from 192.168.122.58 (192.168.122.58): icmp_seq=2 ttl=64 time=61.5 ms
  >```

- If the ping command fails or does not return anything, you need to manually look for your IP. This is a common challenge: just follow the method suggested [above](https://github.com/tulliolo/mobybolt/wiki/operating-system#install-avahi).

You should now be able to reach your PC, either with the hostname **`mobybolt.local`** or an IP address like **`192.168.X.Y`**.

# Access with Secure Shell

Now it's time to connect to the MobyBolt via Secure Shell (SSH) and get to work. For that, we need an SSH client.

>ℹ️ Connection details:
>- hostname: mobybolt.local (or IP address)
>- port: 22
>- username: admin
>- password: Password [ A ] 

## Access with Secure Shell in Linux/MacOS

Open a terminal and type:

>```ShellSession
>$ ssh admin@mobybolt.local
>> The authenticity of host 'mobybolt.local (192.168.122.58)' can't be established.
>> ED25519 key fingerprint is SHA256:RbaJtfc7Xl0OM7VIDZj8WfvT8HhzRyRWK1pbs5BJp+M.
>> This key is not known by any other names.
>> Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
>> Warning: Permanently added 'mobybolt.local' (ED25519) to the list of known hosts.
>> admin@mobybolt.local's password: 
>> Linux mobybolt 6.1.0-18-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.76-1 (2024-02-01) x86_64
>>
>> The programs included with the Debian GNU/Linux system are free software;
>> the exact distribution terms for each program are described in the
>> individual files in /usr/share/doc/*/copyright.
>>
>> Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
>> permitted by applicable law.
>> Last login: Mon Apr  1 12:10:27 2024 from 192.168.122.1
>```

Type **`yes`** when the security banner appears (only the first time) and then insert **`Password [ A ]`** when prompted. 

>:bulb: if you have problems logging in, you can try using the IP address in the form `192.168.X.Y`, instead of `mobybolt.local`, for example:
>
>```ShellSession
>$ ssh admin@192.168.122.58
>> The authenticity of host '192.168.122.58 (192.168.122.58)' can't be established.
>> ED25519 key fingerprint is SHA256:RbaJtfc7Xl0OM7VIDZj8WfvT8HhzRyRWK1pbs5BJp+M.
>> This host key is known by the following other names/addresses:
>>     ~/.ssh/known_hosts:8: mobybolt.local
>> Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
>> Warning: Permanently added '192.168.122.58' (ED25519) to the list of known hosts.
>> admin@192.168.122.58's password: 
>> Linux mobybolt 6.1.0-18-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.76-1 (2024-02-01) x86_64
>>
>> The programs included with the Debian GNU/Linux system are free software;
>> the exact distribution terms for each program are described in the
>> individual files in /usr/share/doc/*/copyright.
>>
>> Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
>> permitted by applicable law.
>> Last login: Mon Apr  1 16:45:21 2024 from 192.168.122.1
>```

## Access with Secure Shell in Windows

Download and install [Putty](https://www.putty.org/).

Start Putty. 

To the left tree, select **`Session`** and type the following values in the boxes to the right:
- **`Hostname (or IP Address)`**: `admin@mobybolt.local` (or the IP Address in the form `admin@192.168.X.Y`)
- **`Port`**: 22

Press the button **`OPEN`**. When a `PuTTy security alert` banner appears, press the **`Accept`** button and finally type your **`Password [ A ]`**

## Exit from Secure Shell

You can exit your session at any time by:

>```ShellSession
>$ exit
>```
