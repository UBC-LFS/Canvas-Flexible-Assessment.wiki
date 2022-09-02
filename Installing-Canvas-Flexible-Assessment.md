```
$ sudo apt update
$ sudo apt install python3-pip python3-dev libpq-dev postgresql postgresql-contrib
```
```
$ git clone https://github.com/UBC-LFS/Canvas-Flexible-Assessment.git
```
```
~$ cd Canvas-Flexible-Assessment
~/Canvas-Flexible-Assessment$ conda create -n django_env python=3.9
~/Canvas-Flexible-Assessment$ conda activate django_env
~/Canvas-Flexible-Assessment$ pip install -r requirements.txt
```
```
$ sudo -u postgres psql
```
```
postgres=# CREATE DATABASE flexible_assessment_db;
postgres=# CREATE USER flexible_assessment_user WITH PASSWORD <password>;
postgres=# GRANT ALL PRIVILEGES ON DATABASE flexible_assessment_db TO flexible_assessment_user;
```
```
~$ cd Canvas-Flexible-Assessment/flexible_assessment
```
```
~/Canvas-Flexible-Assessment/flexible_assessment$ mkdir log configs
```
```
~/Canvas-Flexible-Assessment/flexible_assessment$ nano configs/flexible_assessment.json
```
```
{
    "https://canvas.instructure.com": [{
        "default": true,
        "client_id": "<client_id>",
        "auth_login_url": "https://<canvas_domain>/api/lti/authorize_redirect",
        "auth_token_url": "https://<canvas_domain>/login/oauth2/token",
        "key_set_url": "https://<canvas_domain>/api/lti/security/jwks",
        "key_set": null,
        "private_key_file": "<private_key>.key",
        "public_key_file": "<public_key>.key",
        "deployment_ids": ["<deployment_id>"]
        }]
}
```
