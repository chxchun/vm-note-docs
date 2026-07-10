# rabbitmq 添加用户及授权

rabbitmqctl add_user username password  
rabbitmqctl set_user_tags username administrator  

rabbitmqctl set_permissions -p / username ".*" ".*" ".*"  