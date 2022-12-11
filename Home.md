Welcome to the docker-kong- wiki!

# 安装网络连接方式
docker network create kong-net

# 安装数据库
docker pull postgres:9.6

docker run -d --name kong-database  --network=kong-net -p 5432:5432   -e "POSTGRES_USER=kong"  -e "POSTGRES_DB=kong" -e "POSTGRES_PASSWORD=kong"  postgres:9.6

# 绑定数据库
docker run --rm --network=kong-net -e "KONG_DATABASE=postgres" -e "KONG_PG_HOST=kong-database" -e"KONG_PG_PASSWORD=kong" -e "KONG_CASSANDRA_CONTACT_POINTS=kong-database" kong:1.5.1 kong migrations bootstrap

# 启动kong
docker pull kong:1.5.1

docker run -d --name kong \
     --network=kong-net \
     -e "KONG_DATABASE=postgres" \
     -e "KONG_PG_HOST=kong-database" \
     -e "KONG_PG_PASSWORD=kong" \
     -e "KONG_CASSANDRA_CONTACT_POINTS=kong-database" \
     -e "KONG_PROXY_ACCESS_LOG=/dev/stdout" \
     -e "KONG_ADMIN_ACCESS_LOG=/dev/stdout" \
     -e "KONG_PROXY_ERROR_LOG=/dev/stderr" \
     -e "KONG_ADMIN_ERROR_LOG=/dev/stderr" \
     -e "KONG_ADMIN_LISTEN=0.0.0.0:8001, 0.0.0.0:8444 ssl" \
     -p 8000:8000 \
     -p 8443:8443 \
     -p 8001:8001 \
     -p 8444:8444 \
     kong:1.5.1

# 安装UI界面

docker pull pgbi/kong-dashboard

docker run --rm  \
--network=kong-net \
-p 8080:8080 \
pgbi/kong-dashboard start \
--kong-url http://kong:8001

# Konga
* Konga可以 观察到现在 Kong 的所有的配置
* 注意用户名、密码、数据库名称等配置
docker pull pantsel/konga
 
docker run  -d -p 1337:1337 \
        --network kong-net \
        --name konga \
        -e "DB_ADAPTER=postgres" \
        -e "DB_URI=postgresql://kong:kong@kong-database/kong" \
        pantsel/konga

浏览器访问 http://124.71.23.195:1337

# 创建服务
* curl -i -X POST --url http://124.71.23.195:8001/services/ --data 'name=aoho-blog' --data 'url=http://blueskykong.com/'
* 路由:   curl -i -X POST --url http://124.71.23.195:8001/services/aoho-blog/routes --data 'hosts[]=blueskykong.com' --data 'paths[]=/api/blog'

# jwt认证插件
* 安装插件: curl -i -X POST --url http://124.71.23.195:8001/routes/b1c13fad-060e-4b2e-bd1a-e87b1bfc0004/plugins --data 'name=jwt'
* 用户: curl -i -X POST --url http://124.71.23.195:8001/consumers/ --data"username=aoho"
* 查看凭证: curl -i -X POST --url http://124.71.23.195:8001/consumers/aoho/jwt --header "Content-Type:application/x-www-form-urlencoded"