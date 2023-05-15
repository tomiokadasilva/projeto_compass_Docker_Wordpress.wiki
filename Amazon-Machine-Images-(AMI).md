### **Amazon Machine Images (AMI)**

Agora iremos criar nossa Imagem de Máquina da Amazon (AMI) usando a AWS CLI. A AMI servirá para que caso tenhamos que provisionar novas instâncias, podemos realizar a partir de uma imagem pré-configurada que contenha todos os passos anteriores. Assim, dispensando a repetição de comandos.

Para essa configuração, siga os passos à seguir:

1.  Inicie uma instância EC2 da qual você deseja criar a AMI. Verifique se a instância está em um estado que permite a criação de AMIs (por exemplo, em execução ou parada).
2. Se você quiser adicionar tags à AMI para uma melhor organização e identificação, você pode usar o comando create-tags para adicionar tags à instância:
   ```
   aws ec2 create-tags --resources <instance-id> --tags Key=<tag-key>,Value=<tag-value>
   ```
  > Substitua `<instance-id>` pelo ID da instância EC2 e `<tag-key>` e `<tag-value>` pelo par chave-valor da tag desejada.

<br>

3. Para criar a imagem, você pode executar o comando como no exemplo:
```   
aws ec2 create-image --instance-id <instance-id> --name "Minha AMI" --description "Minha AMI personalizada"
```
4. Você pode verificar o progresso da criação do AMI usando o comando `aws ec2 describe-images --image-ids <ami-id>`

<br>