To access AWS, we use `ssh`.

## Generate public key

- Create the RSA Key Pair

    ```
    $ ssh-keygen -t rsa
    ```

    You will see:

    ```
    Generating public/private rsa key pair.
    Enter file in which to save the key (/home/demo/.ssh/id_rsa): 
    Enter passphrase (empty for no passphrase): 
    Enter same passphrase again: 
    Your identification has been saved in /home/demo/.ssh/id_rsa.
    Your public key has been saved in /home/demo/.ssh/id_rsa.pub.
    The key fingerprint is:
    4a:dd:0a:c6:35:4e:3f:ed:27:38:8c:74:44:4d:93:67 demo@a
    The key's randomart image is:
    +--[ RSA 2048]----+
    |          .oo.   |
    |         .  o.E  |
    |        + .  o   |
    |     . = = .     |
    |      = S = .    |
    |     o + = +     |
    |      . o + o .  |
    |           . o   |
    |                 |
    +-----------------+
    ```

## Add public key to AWS

With secret key to AWS, Admin can grant user access right:

```
cat /you/.ssh/id_rsa.pub | ssh -i MyKeyPair.pem user@ec2-instance.com "cat >> .ssh/authorized_keys"
```

## Upload files to AWS from local machine

Using scp or Filezilla
> ref: http://angus.readthedocs.io/en/2014/amazon/transfer-files-between-instance.html

```shell
$ scp <local_file_path> user@ec2-instance.com:<remote_file_path>
```