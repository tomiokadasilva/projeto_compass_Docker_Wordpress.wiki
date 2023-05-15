### **Amazon Web Services Relational Database Service (RDS)**

Agora iremos configurar nossa instância Amazon RDS que será usado para armazenar nosso banco de dados MySQL, que o WordPress irá usar para armazenar posts, páginas, comentários e outros dados do site.

Para isso, será necessário realizar as etapas listadas à seguir:

1. Crie um security group que irá permitir tráfego de entrada na sua instância RDS. Por exemplo:
```
aws ec2 create-security-group --group-name my-db-sg --description "Security Group do meu DB"
```

2. Configure o security group para permitir o tráfego de entrada para sua instância RDS. Por exemplo:
```
aws ec2 authorize-security-group-ingress --group-name my-db-sg --protocol tcp --port 3306 --cidr 0.0.0.0/0
```

3. Crie sua instância RDS com o MySQL Engine com o seguinte provisionamento:

```
aws rds create-db-instance \
    --db-instance-identifier mydbinstance \
    --allocated-storage 20 \
    --db-instance-class db.t2.micro \
    --engine mysql \
    --master-username mymasteruser \
    --master-user-password mymasterpassword \
    --vpc-security-group-ids my-db-sg \
    --availability-zone us-east-1a \
    --db-subnet-group-name mydbsubnetgroup \
    --preferred-maintenance-window "Mon:03:00-Mon:04:00"
```
4. Aguarde que sua instância RDS seja criada. Você pode usar o comando `describe-db-instances` para checar o status da sua instância.

5. Conecte-se à instância RDS usando o cliente MySQL, como o MySQL command-line client ou MySQL Workbench. Você pode encontrar o endpoint da instância RDS através do comando `describe-db-instances` com a opção `--query` para retornar a URL do endpoint.

<br>