### **Application Load Balancer (ALB)**


O ALB servirá para distribuir o tráfego recebido pela aplicação para diferentes alvos, como Instâncias EC2, containers e endereços de IP. Ele opera na camada 7 do modelo OSI, tornando possível a tomada inteligente de decisões baseada no conteúdo das chamadas HTTP/HTTPS.

 Para configurar o ALB usando AWS CLI você pode seguir os seguintes passos:
 1. Crie um target group. Um target group nada mais é do que um agrupamento lógico de alvos para onde você deseja distribuir o tráfego da sua aplicação. Você pode criar esse grupo usando o comando `create-target-group`, especificando alguns atributos. Como no exemplo abaixo:

 ```
aws elbv2 create-target-group \
  --name my-target-group \
  --protocol HTTP \
  --port 80 \
  --target-type instance \
  --vpc-id <seu-endereço-vpc>
 ```
> Substitua `seu-endereço-vpc` pelo IF da sua VPC onde suas instâncias EC2 estão criadas.

<br>

2. Registre os Alvos como no exemplo abaixo:

```
aws elbv2 register-targets \
  --target-group-arn <target-group-arn> \
  --target Id =<instance-id>
```

>Substitua `<target-group-arn>` com o ARN do grupo alvo que você criou no passo anterior, E substitua `<instance-id>` com o ID da instância EC2 que você deseja registrar como alvo.

<br>

3. Crie seu Load Balancer como no exemplo:
```
aws elbv2 create-load-balancer \
  --name my-load-balancer \
  --subnets <ids-da-subnet-separado-por-virgula> \
  --security-groups <ids-dos-security-groups-separado-por-virgula> \
```
> Substitua `<ids-da-subnet-separado-por-virgula>` pelos IDs das subnets que você deseja que o ALB seja implantado. Substitua `<ids-dos-security-groups-separado-por-virgula>` com os IDs dos security groups que você deseja associar com o ALB.

<br>

4. Configure os listeners como no exemplo abaixo:
```
aws elbv2 create-listener \
  --load-balancer-arn <load-balancer-arn> \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=<target-group-arn>
```

> Substitua `<load-balancer-arn>` com o ARN do ALB que você criou no terceiro passo. E substitua `<target-group-arn>` com o ARN do grupo alvo criado.
 
<br>

5. Verifique a configuração do ALB com o comando 

```
aws elbv2 describe-load-balancers
```
> Esse comando irá mostrar os detalhes de do ALB, incluindo o status atual e configurações.