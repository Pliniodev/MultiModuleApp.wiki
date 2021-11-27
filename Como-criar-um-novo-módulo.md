# Criando um novo módulo

#### Passo 1 -> File->New->New Module

![image](https://user-images.githubusercontent.com/50078639/143679146-97680c2a-7a8f-4d32-8c46-0a4002370c06.png)


#### Passo 2 -> uma nova janela se abrirá.
1. selecione a esquerda, ->> **Android Library** <<-
2. Dê um nome ao módulo, pode ser o nome da feature ou da api, no nosso caso aqui é da api "jsonplaceholder"
3. No campo "Package name" escreva nesse padrão "feature.nomedafeatureouapi" (Aqui o nome da feature é tudo junto)
4. Repare se os nomes em "Module name" e "Package name" estão com letra minúscula
5. Clique em finish

![image](https://user-images.githubusercontent.com/50078639/143679201-4a9b61f1-d93c-4801-80d9-80eec0fb5fd3.png)

#### Passo 3 -> Pode aparecer essa janela.
Aqui é só a IDE perguntando se pode versionar os arquivos (adicionar ao staging do git) clique em Add
![image](https://user-images.githubusercontent.com/50078639/143679460-0fec46b9-a843-4f12-ac08-c8952c967e77.png)


![image](https://user-images.githubusercontent.com/50078639/143679669-04f5c009-41b7-41b0-8b4f-0e044c1ee0b5.png)

#### Passo 4 -> Veja como ficou nosso módulo
É bem importante que se mantenha assim, as pastas da feature devem ser criadas dentro da pasta com o nome da feature (nesse caso jsonplaceholder)

***

# Configurando o gradle

![image](https://user-images.githubusercontent.com/50078639/143679937-db53b749-7f8d-4a07-b748-fea56edbb252.png)

Após a criação do módulo a IDE já cria um arquivo gradle básico, mas no nosso projeto temos uma configuração já pronta para todos os arquivos gradle, você pode simplesmente copiar e colar de um outro módulo.


![image](https://user-images.githubusercontent.com/50078639/143680009-8b7f1c6f-1182-4585-95c5-97e5e27958a3.png)

Caso seja necessário alterar algo no gradle, como adicionar uma nova dependência, isso deve ser feito no arquino dependencies.kt, e depois deve ser colocado no gradle seguindo os padrões propostos no gradle do projeto.

Após a alteração do gradle sincronize o projeto.

Pronto, agora o novo módulo já está pronto para ser utilizado, LEMBRE-SE DE FAZER ISSO EM UMA NOVA BRANCH 😀




 
