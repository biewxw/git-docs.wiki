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



<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image4.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image4.png "image_tooltip")




<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image5.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image5.png "image_tooltip")


**Atualizando o repositório remoto**

Com o repositório remoto vinculado e com as alterações commitadas, podemos agora atualizar o repositório remoto utilizando o comando “git push -u origin master”.



<p id="gdcalert6" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image6.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert7">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image6.png "image_tooltip")


**Criando uma branch remota**

Agora com as atualizações realizadas, podemos também clonar o repositório em outro local e então criar uma nova branch que será futuramente a branch remota.



<p id="gdcalert7" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image7.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert8">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image7.png "image_tooltip")


**Realizando as alterações**

Com a branch criada podemos agora realizar as simples alterações para posteriormente commitarmos.



<p id="gdcalert8" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image8.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert9">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image8.png "image_tooltip")


**Enviando as alterações**

Com a alteração realizada podemos então realizar o commit e enviar as alterações para a nossa remota dentro do repositório do Github.



<p id="gdcalert9" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image9.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert10">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image9.png "image_tooltip")




<p id="gdcalert10" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image10.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert11">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image10.png "image_tooltip")


**Conclusão**

Agora com a branch remota atualizada é possível acessá-la em qualquer outro repositório local utilizando apenas o comandos “git checkout [nome_da_branch]”, dessa forma será possível acessar a branch já com as suas alterações.

**Extra**

**Pull**: Caso seja necessário buscar o conteúdo de outra branch mas sem precisar alterar para ela, é possível realizar tal feito utilizando o comando “git pull origin [nome_da_branch]”.

**Merge**: Caso queiramos realizar o merge entre duas branchs podemos utilizar o comando “git merge [nome_da_branch]” estando na branch de destino

**Rebase**: Caso seja necessário atualizar o histórico de commits de forma linear, podemos utilizar então o comando “git rebase [nome_da_branhc]” estando na branch de destino.
