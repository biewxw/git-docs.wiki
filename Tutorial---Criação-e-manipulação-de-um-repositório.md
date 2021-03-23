**Tutorial: Passo-a-passo de versionamento de um repositório**

**Criando uma branch remota**

Iniciando o repositório através do comando “git init”.

![alt_text](https://lh4.googleusercontent.com/c17egSkN2tFzPNvVUhB8FLWdQsULjLAkBRFHqZWG-Cjtne94OMAv0yox96zZKW51i83gGJlTzm1jHNNSgVhsylAVYSUCY0hkGRpMyiBQL_g9fCraje_WleQvhzQPbUpPECGutQEu)

**Adicionando os arquivos alterados**

Com o repositório criado é possível então adicionar novos arquivos e fazer o commit deles. É o commit que irá registrar essas alterações adicionadas no histórico de versão do repositório.

![alt_text](https://lh4.googleusercontent.com/miMn7aH_hR2_Gl-Sw0B_TqajSjvt3CCx1RjuYLupZ9JG2Dj75IV-qCvYbv7Dnw5U-Jf8JTFjho8W7qdaFOu9ikDebaGJs3293hBs8rKA0FJXeTfNm7fuubtTL1m6UvjCG2mAOx6Y)
![alt_text](https://lh6.googleusercontent.com/m2CeQf0aTTqMVNXBoufgpeQLonTZpAgxZHsTM8aUJoXKIU7CPOjwCUGgHPv1ED3qZ7tr7rq5MIywB7UkgttCkHYc_nbVyyEsMPvZ8ABCbvrmRSp-ItkNQAWomriHIdXNBdDPa7bA)


**Adicionando um repositório remoto**

Com o repositório local criado e alterado, podemos agora criar um novo repositório remoto e vincular ele ao nosso repositório local.

![alt_text](https://lh4.googleusercontent.com/p0fOemwPnhLvKPbCCO19JUlpj0swon-wc9vJ19i6s1dIGb9bde_d1n7lYcFeQ5xwAZWVwOr23IQvax-oGz1yK4Vfh1mPjgXjCJllkZ1fk4Er8HGIhZomyKjLt2urDp2ZlWSLU70k)
![alt_text](https://lh6.googleusercontent.com/544Nt9GvgdSRrLWa6dd3vIEXR6eRcW3UYqf86lVMEpXfAKdlC3BuelHSDv31hNvf4oS4biNvjdArNvNWrpNXSfadZj1S0EA1Ci5ddM-qt4dd18tz0WzbUrPFTHhkFLqDfke5Y3x4)

**Atualizando o repositório remoto**

Com o repositório remoto vinculado e com as alterações commitadas, podemos agora atualizar o repositório remoto utilizando o comando “git push -u origin master”.

![alt_text](https://lh4.googleusercontent.com/c5bpr3fKhnB4AYbIoHi2JICS0ouilpjPaKSDvFkKxuX4gy9PunH-r31aTcqkgK_AbzZG70edcku4N71TjvdeAkJrDcLwFEGmsRs-qCKAlS8svWcxSjZbPKHWu3MeOVS7KPsb21Yl)

**Criando uma branch remota**

Agora com as atualizações realizadas, podemos também clonar o repositório em outro local e então criar uma nova branch que será futuramente a branch remota.

![alt_text](https://lh6.googleusercontent.com/QHbmbAPaPdC_q0pz4Ir3kVaRUEqeudWPUeisfjq1dT04CG5c2XYpSG1ayqG4w1fvITY7uYigjcaatqnvXvESA5Bi0RnDM1EVdYbBQ4WZ70ZAIYmd1kUsq12pWcfwJ6sIXKAmcnc0)

**Realizando as alterações**

Com a branch criada podemos agora realizar as simples alterações para posteriormente commitarmos.

![alt_text](https://lh5.googleusercontent.com/Hogudesl6wmjdnmPcuudEKps5TRLodA5gu2gjnCPr_8wlfz5x1XodTcVV7wz8pCnSLeV_LuibC_K9xXGApO7d4-6vLRdxojARxTphTBogmdwqLL_eSHqJ2p9b6QqOoq6UVE_PH4_)

**Enviando as alterações**

Com a alteração realizada podemos então realizar o commit e enviar as alterações para a nossa remota dentro do repositório do Github.

![alt_text](https://lh6.googleusercontent.com/-ixx4G35LOg9kuSMYTaWTowvfht_XRHAgZZxhwTi6gO8KWogwn-mNzELrIcL2-wHJfA40xtDGO5wrdPFJJnfsJ5kawz5E1A7ieyxzHc6ydcKcXSrqXZwY7pLzh3N-jYWvpRMijpA)
![alt_text](https://lh4.googleusercontent.com/usUSDhHb0-7n9Mj_Mv7GoHEgGpgEzoav8Qhm5DvakuMrQyIGm9wpeP1nzNfi8cn8oLFHa2anBEfK3CNpDVR5FGPZmWAMrMdI6bVFZlM-hiOhvoi0hsEGudpq_srtfQQlFnNgj4W9)

**Conclusão**

Agora com a branch remota atualizada é possível acessá-la em qualquer outro repositório local utilizando apenas o comandos “git checkout [nome_da_branch]”, dessa forma será possível acessar a branch já com as suas alterações.

**Extra**

**Pull**: Caso seja necessário buscar o conteúdo de outra branch mas sem precisar alterar para ela, é possível realizar tal feito utilizando o comando “git pull origin [nome_da_branch]”.

**Merge**: Caso queiramos realizar o merge entre duas branchs podemos utilizar o comando “git merge [nome_da_branch]” estando na branch de destino

**Rebase**: Caso seja necessário atualizar o histórico de commits de forma linear, podemos utilizar então o comando “git rebase [nome_da_branhc]” estando na branch de destino.
