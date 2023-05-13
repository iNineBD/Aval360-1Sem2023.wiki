<h1 align="center">🚨Sprint-3 24/04/23 a 14/05/23</h1>

# 🎯Objetivos da Sprint
A Terceira Sprint tem por objetivos a realização:
- Controle de Perfis: Fundamental para a aplicação, contendo o cadastro e login de usuários
- Controle de Usuários: Gerenciamento de Integrantes, dados e informações do sistema
- Controle de Sprints: Importante para realizar os prazos e os planejamentos com base nas datas

<h1 align="center">😀Controle de Perfis</h1>
Em diversas aplicações e sistemas, a implementação de um controle de perfis com cadastro e login é fundamental para garantir a segurança e experiência do usuário. Esse controle possibilita o gerenciamento de usuários, permitindo que eles criem contas, acessem informações personalizadas e interajam com o sistema de forma segura. 
Este controle, através do login inicial, faz a distinção de quem é Administrador, pra quem é Integrante. E após essa validação, são apresentadas as informações corretas.<br>
Os dados de cadastro ja estão sendo automaticamente vinculados com o restante da aplicação.

<h2 align="center">Login</h2>
Como padrão, são necessários CPF e SENHA do Usuário para login.<br>
No primeiro login, o Integrante devera entrar com o código de acesso do seu time (disponível para visualização no controle de times) fornecido pela instituição.

***

https://github.com/iNineBD/1Sem2023/assets/117841950/89e501a4-f905-4c56-8593-ca0f97186f3f

<h2 align="center">Cadastro</h2>
São necessários para cadastro os seguintes dados: Nome completo, CPF, data de nascimento(dd/mm/aaaa), senha.

***

https://github.com/iNineBD/1Sem2023/assets/117841950/f32b130f-07d3-4279-9044-222a49ef43c1

<h2 align="center">Dados Salvos em Json</h2>

![image](https://github.com/iNineBD/1Sem2023/assets/117841950/debefc01-afe7-4da2-a89d-1a02cce9cf10)

<h2 align="center">Checklist Controle de Perfis</h2>

- [x] Login
- [x] Cadastro
- [x] Reconhecimento Integrante/Administrador
- [x] Senha Criptografada
- [x] Validação CPF

<h1 align="center">🧑🏻Controle de Usuários</h1>
O controle de usuários é fundamental para garantir a segurança, privacidade e gerenciamento correto de dados dos Usuários.<br>
Com o controle de usuários, você pode definir diferentes níveis de acesso e permissões para cada usuário, de acordo com o seu papel na aplicação. Assim, fazendo com que o administrador obtenha acesso completo á aplicação e ao banco de dados, enquanto o Integrante poderá somente realizar a avaliação 360°.

***

https://github.com/iNineBD/1Sem2023/assets/117841950/d63fec6d-f4d1-425d-a893-456cf66955c5

<h2 align="center">Checklist Controle de Usuários</h2>

- [x] Editar Usuários
- [x] Excluir Usuários
- [x] Promover Integrantes á Administrador

<h1 align="center">📌Controle de Sprints</h1>

Com o controle de sprints, você pode gerenciar e acompanhar as avaliações realizadas em ciclos curtos e iterativos, facilitando o controle e a gestão da aplicação.
Com o controle de sprints, você pode criar, editar, visualizar e excluir sprints, bem como gerenciar as tarefas atribuídas a cada uma delas.

https://github.com/iNineBD/1Sem2023/assets/117841950/37bad4d2-0eba-49f1-ab45-048e6edf2a21

<h2 align="center">Checklist Controle de Sprints</h2>

- [x] Criar nova Sprint
- [x] Visualizar Sprint
- [x] Editar Sprint
- [x] Excluir Sprint

# ✔Requisitos Necessários para o funcionamento do sistema 

Atualize o pip:
```sh
pip install --upgrade pip
```
Instale o modulo pwinput:
```sh
pip install pwinput
```

<h1 align="center">🔥Burndown</h1>

[![Alt Text](https://github.com/iNineBD/1Sem2023/assets/117841950/6e52b577-005a-4620-83ba-da9732036351)](https://fatecspgov.sharepoint.com/:x:/r/sites/API-1semestre/Shared%20Documents/General/Controle/Burndown%20-%20iNine.xlsx?d=w384dbeb48e7f4130bf8b069653f09751&csf=1&web=1&e=XE3g2R)


