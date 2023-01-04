Após a instalação do XAMPP, é necessário realizar a criação do banco de dados:

1. Primeiro é necessário executar o XAMPP Control Painel.

2. Ao abrir o XAMPP Control Painel, inicie os servidores 'Apache' e 'MySQL', conforme imagem abaixo:

3. Clique na ação *Admin* referente ao serviço 'MySQL'. Neste momento, será aberto o SGDB phpMyAdmin. Basta ir na aba *SQL* do phpyMyAdmin e depois digitar o comando:
```
CREATE DATABASE carvavi;
```

4. Após criar o banco de dados, realize o _download_ da 
[base.de.dados.zip](https://github.com/Yamilla/carvavi/files/10347916/base.de.dados.zip)
 em qualquer lugar de sua preferência.

5. No phpmMyAdmin, ir no banco de dados "carvavi" que foi criado, na aba *importar* e selecione o arquivo .zip decorrente do __download__ realizado no passo 4. Após a importação, as tabelas serão criadas e você estará pronto(a) para [inicializar](https://github.com/Yamilla/carvavi/wiki/Inicializar-a-aplica%C3%A7%C3%A3o) o sistema.

