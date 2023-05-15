### **Elastic File System (EFS)**

Agora, iremos configurar nosso Amazon Elastic File system (EFS) em uma instância EC2 e torná-lo persistente para armazenar arquivos privados dos serviços que utilizaremos à seguir.

Para montar nosso EFS, você pode seguir o seguinte passo a passo<br>
1. Crie um Sistema de Arquivos EFS em sua conta AWS. Anote o `File System ID` para o sistema de arquivos que você criou. <br>
2. Configure um novo grupo de segurança e permitir tráfego de entrada do NFS que está atrelado ao Sistema de Arquivos EFS.
3. Instale o NFS-utils na sua instância EC2 usando o comando:
```
sudo yum install -y nfs-utils
```
<br>

4. Crie um diretório em sua instância EC2 que servirá como ponto de montagem para o sistema de arquivos EFS com o comando:
```
sudo mkdir /mnt/my-efs
```
<br>

5. Monte o sistema de arquivos EFS no diretório do ponto de montagem que você criou usando o comando :
```
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard, timeo=600,retrans=2 \
fs-12345678.efs.us-west-2.amazonaws.com:/ /mnt/my-efs
``` 
> Substitua `fs-12345678` com o File System ID do seu sistema de arquivos EFS.

<br>

6. Para  tornar a montagem persistente em caso de reinicializações é necessário adicionar uma entrada ao arquivo `/etc/fstab`. Por exemplo:
```
fs-12345678.efs.us-west-2.amazonaws.com:/ /mnt/my-efs nfs4 \    nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 0 0
```
> Isso adiciona uma entrada ao arquivo `/etc/fstab` que informa ao sistema para montar o sistema de arquivos EFS em `/mnt/my-efs` usando as mesmas opções do comando mount acima. Isso garante que o sistema de arquivos EFS seja montado automaticamente sempre que a instância do EC2 for iniciada.

<br>