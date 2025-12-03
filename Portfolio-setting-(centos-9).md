### docker
```shell
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install -y docker-ce
sudo usermod -aG docker ec2-user
sudo systemctl start docker
sudo chmod 666 /var/run/docker.sock
```

### docker compose
```shell
sudo curl -L "https://github.com/docker/compose/releases/download/v2.24.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chown ec2-user:ec2-user /usr/local/bin/docker-compose
sudo chmod 777 /usr/local/bin/docker-compose
```

### git
```shell
sudo yum install -y git
```

### mariadb
```
git clone https://github.com/qtsky89/portfolio.git -b master
cd /home/ec2-user/portfolio/compose/mariadb
./init.sh
echo "MARIADB_PASSWORD=X" > .env
docker-compose up -d
```

### portfolio
```shell
cd /home/ec2-user/portfolio/compose/portfolio
./init.sh

cat > ./my_settings.py << EOL
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'portfolio',
        'USER': 'X',
        'PASSWORD': 'X',
        'HOST': 'X',
        'PORT': '3308'
    }
}

SECRET_KEY = '+t1vz0s_70agt%1d8-=3ie1imd7=1c!u=$n=6tej^&+-*75yvz'
EOL
```

### docker exec -it XX bash
```shell
. /home1/irteam/venv/bin/activate
cd /home/irteam/apps/portfolio/django
./manage.py migrate
docker-compose up -d
```

### mariadb (http://X:3309, X:X)
```sql
INSERT INTO `django_app_project` (`name`, `image`, `constraint`, `created_date`, `link`) VALUES 
('ClouD Search', 'https://wonhee-image.s3.ap-northeast-2.amazonaws.com/clous.png', 'company', '2024-01-20 00:00:01', 'clous'),
('CI CD Builder', 'https://wonhee-image.s3.ap-northeast-2.amazonaws.com/citrus.png', 'company', '2024-01-20 00:00:02', 'citrus'),
('Golang Search Library', 'https://wonhee-image.s3.ap-northeast-2.amazonaws.com/gosas.png', 'company', '2024-01-20 00:00:03', 'gosas'),
('Search DevOps', 'https://wonhee-image.s3.ap-northeast-2.amazonaws.com/devops.png', 'company', '2024-01-20 00:00:04', 'devops'),
('Portfolio', 'https://wonhee-image.s3.ap-northeast-2.amazonaws.com/portfolio.png', 'personal', '2024-01-20 00:00:05', 'portfolio');
```

### add swap
```shell
$ free -m
$ sudo fallocate -l 512M /swapfile
$ sudo chmod 600 /swapfile
$ sudo mkswap /swapfile
$ sudo swapon /swapfile
$ echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
$ free -m
```