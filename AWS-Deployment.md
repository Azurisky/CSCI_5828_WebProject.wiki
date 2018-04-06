Create EC2 Instance and build up Django project

### Environment setup
[Amazon tutorial](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create-deploy-python-django.html#python-django-setup-venv)

1. Create and activate virtual env
```shell
~$ virtualenv ~/eb-virt
~$ source ~/eb-virt/bin/activate
```

2. Install Django using pip
```shell
(eb-virt)~$ pip install django==1.11.0
```

3. Verify
```shell
(eb-virt)~$ pip freeze
Django==1.11
pytz==2018.3
```

## Upload project from local machine

Using scp or Filezilla
> ref: http://angus.readthedocs.io/en/2014/amazon/transfer-files-between-instance.html

```shell
$ scp <local_file_path> ec2-user@ec2-18-219-216-0.us-east-2.compute.amazonaws.com:<remote_file_path>
```

## Run application

1. Activate Django virtual environment

    ```shell
    ~$ source ~/eb-virt/bin/activate
    ```

2. Run application in Screen: 

    > [What is Screen](https://wiki.archlinux.org/index.php/GNU_Screen)

    - Check if there is current screen running the application

    ```shell
    # see the detached screen
    $ screen -ls
    ```

    If there is an existing screen you will see: 

    Note: [See how to attach an existing screen](#attach_screen)

    ```shell
    [ec2-user@ip-172-31-32-130 ~]$ screen -ls
    There is a screen on:
    	13354.pts-0.ip-172-31-32-130	(Detached)
    1 Socket in /var/run/screen/S-ec2-user.
    ```

    Note: `13354.pts-0.ip-172-31-32-130` is screen id

    If no screen is running, you will see: 

    Note: [See how to open a new screen](#open_screen)

    ```shell
    [ec2-user@ip-172-31-32-130 ~]$ screen -ls
    No Sockets found in /var/run/screen/S-ec2-user.
    ```

    - <a name="open_screen"></a>Open a new screen

    ```shell
    $ screen
    ```

    - <a name="attach_screen"></a>Access an existing screen

    ```shell
    # attach the screen
    $ screen -r <screen id>
    ```

    - <a name="detach_screen"></a>Detach the screen

    ```shell
    # detach the screen
    Ctrl + a + d
    ```

3. Run Django project: 

    Note: need to run on  `0.0.0.0:8080` because of AWS setting

    ```
    python manage.py runserver 0.0.0.0:8080
    ```

    When the application is successfully running, [detach the screen](#detach_screen) to leave the program running at the background
    