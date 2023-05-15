### **Virtual Private Network (VPC)**

Uma VPC é um ambiente de redes dentro da AWS que nos permite criar uma seções isoladas da Cloud AWS. Nesse ambiente, podemos provisionar alguns recursos, como instâncias EC2, Banco de Dados RDS, Load balancers Elásticos na rede virtual que nós definirmos.

Nesse projeto iremos configurar toda nossa arquitetura dentro  da AWS iniciando pela VPC, já que os demais elementos irão ser disponibilizados dentro da VPC. Isso irá incluir as subnets que iremos utilizar, tabelas de rota, Internet Gateway e NAT Gate.

Dessa forma, iremos criar ambientes seguros e isolados, podendo nos dar escalabilidade e flexibilidade dentro da cloud.

Para configurar nossa VPC, siga os passos à seguir:

<br>

1. Instale e Configure a AWS CLI em sua máquina local.
2. Você pode criar sua VPC usando o comando `create-vpc`, como no exemplo abaixo:
```
aws ec2 create-vpc --cidr-block <CIDR block> --region <region>
```
> Substitua o `<CIDR block>` com o block de endereços de IP que você deseja atrelar à sua VPC. Como por exemplo: `10.0.0.0/16`. substitua `<region>` com o código da região que você deseja criar sua VPC. Por exemplo, `ap-southeast-2`.

<br>

3. O comando acima irá retornar um arquivo JSON contendo os detalhes da VPC recém criada, incluindo seu ID. Copie o ID da VPC, pois você precisará dele para os próximos passos. <br>
4. Agora iremos criar as subnets públicas e privadas que irão compor nossa VPC. Você pode criar uma subnet dentro da sua VPC com o comando `createsubnet` e passando alguns parâmetros como o `vpc-id`, `cidr-block` e `region`. Como no exemplo abaixo: <br>
```
aws ec2 createsubnet --vpc-id <VPC ID> --cidr-block <CIDR block> --region <region>
```
> Substitua o `<VPC ID>` com o ID da VPC que você acabou de criar, e o `<CIDR block>` com o bloco de endereços IP que você deseja atrelar subnet, por exemplo `10.0.1.0/24`.

Basta repetir o procedimento agora para quantas subredes você desejar criar. 

> Algumas boas práticas para se manter em mente são: <br>
> 1. Planeje cuidadosamente os intervalos de endereços IP da sua sub-rede <br>
> 2. Use várias Zonas de Disponibilidade <br>
> 3. Use diferentes tipos de sub-redes (Públicas e Privadas) <br>
> 4. Use grupos de segurança e NACLs apropriados <br>
> 5. Considere o uso de diferentes sub-redes para diferentes camadas  <br>
> 6. Use nomes e tags descritivos <br>

<br>

 5. Você pode criar um Internet gateway com o comando `create-internet-gateway`, especificando `region` e atrelá-lo ao seu VPC com o comando `attach-internet-gateway`, como no exemplo abaixo: 

```
aws ec2 create-internet-gateway --region <region>
aws ec2 attach-internet-gateway --internet-gateway-id <internet gateway ID> --vpc-id <VPC ID> --region <region>
```

> Substitua `<internet gateway ID>` com o ID do internet gateway que foi criado.

<br>

 6. Finalmente, crie uma tabela de rotas pública para a VPC com o comando `create-route-table` e associe ela com subnet criada anteriormente com o comando `associate-route-table`, como no exemplo abaixo: 

```
aws ec2 create-route-table --vpc-id <VPC ID> --region <region>
aws ec2 associate-route-table --route-table-id <route table ID> subnet-subnet ID> --region <region>
```
> Substitua `<route table ID>` com o Id da tabela de rota que acabou de ser criada e subnet ID>` com o ID da subnet criada anteriormente.

<br>

 7. Crie um IP Elástico que você possa associar com o seu Portão NAT com o comando: 
```
aws ec2 allocate-address --region <region>
```
> Guarde o AllocationID que é retornado pelo comando para ser usado nas próximas etapas.

 <br>
 
 8. Crie um Portão NAT usando o Endereço de IP Elástico 
```
aws ec2 create-nat-gateway --subnet-id <public subnet ID> --allocation-id <allocation ID> --region <region>`
```

> Substitua `public subnet ID` pelo ID de uma de suas subnets públicas, e `allocation ID` com o ID retornado pelo comando `allocate-address` na etapa anterior. Anote o ID do Portão NAT retornado pelo comando para as próximas etapas.

 <br>
 
 9. Crie uma tabela de rotas privada que aponte para o Portão NAT: 
```
aws ec2 create-route --route-table-id <private route table ID> --destination-cidr-block 0.0.0.0/0 --nat-gateway-id <NAT gateway ID> --region <region>`
```

> Substituaa `<private route table ID>` com o ID da tabela de rotas privada que você criou anteriormente, e o `<NAT gateway ID>` com o ID retornado pelo comando `create-nat-gateway` no passo anterior

<br>

10. Associe as subnets privadas à tabela de rotas: 

```
aws ec2 associate-route-table --route-table-id <private route table ID> --subnet-id <private subnet ID> --region <region>`
```
> Substitua `<private route table ID>` com o ID da tabela de rotas privada que você criou anteriormente, e `<private subnet ID>` pelo ID da subnet privada.

<br>