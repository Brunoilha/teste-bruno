# Onboarding rápido para novo contratado

## 1. Instalar ferramentas
- Docker
- VS Code
- Git
- node

> Adicione links oficiais de download conforme necessário.

## 2. Clonar o repositório
1. Abra o terminal
2. Execute:
   - `git clone <URL-do-projeto>`
3. Acesse a pasta do projeto:
   - `cd <nome-do-projeto>`
4.  add alterações:
    - ` git add .`
5. criar commit
    - `git commit -m "descrição da alteração"`
6. subir branch
    - `git push -u origin feature/nome-feature`




## 3. Subir o ambiente local
1. Inicie os containers:
   - `docker compose up -d`
2. Verifique se estão rodando:
   - `docker ps`

## 4. Primeiros passos
- Abra o projeto no VS Code
- Leia o `README.md` e a documentação do projeto
- Verifique se há instruções de configuração adicionais
- Rode os testes ou comandos de inicialização do projeto

## 5. Dicas para começar
- Trabalhe em uma branch nova para suas alterações
- Faça commits pequenos e claros
- Configure commits assinados, se o projeto exigir
  - Exemplo de caminho: `infra -> git -> configuração do commit`
- Peça ajuda se algo não funcionar
- Anote dúvidas para revisar com o time
