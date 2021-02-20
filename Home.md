# Fique Experto!
- Se for enviar os arquivos por FTP, crie uma pasta e adicione os arquivos a ela.
- Se você tiver acesso ao terminal: git clone https://github.com/bitts/PagTesouro.git
- Se estiver utilizando Apache ou Nginx, não esqueça modificar a proprietário destes arquivos para que sejam reconhecidos pelo navegador
- Editar arquivo pagtesouro.json colocando nele os Tokens e os Serviços relacionados a ele
- O sistema ira retornar mensagens com todos os tipos de problemas possíveis e serão apresentadas no próprio formulário
- Se você utiliza Joomla e deseja criar um menu para página inclusa em iframe, apontar para o arquivo index.php
- Também dentro do Joomla, através de qualquer Gerenciador de Arquivo (eXtplorer, ProFiles, JCE File Browser, etc) você pode criar uma pasta e enviar os arquivos e pronto! O sistema foi enviado para o servidor, basta adicionar ele como um menu de conteúdo iframe (não faço ideia de como se faz isso - não gosto de Joomla!)
- O arquivo pagtesouro.html é a template do formulário e pode ser modificada para adequar-se melhor a realidade de onde deseja integrar este formulário, atente-se para os detalhes em jQuery e nomes de campos dos inputs caso você realize modificações extravagantes e não esqueça de colocar o identificador {{cod_servico}} dentro do Select dos códigos dos serviços, ele será substituído pelos códigos contidos no arquivo pagtesouro.json 

Entrada:
```
<select id="input_codigoServico" class="form-control" required>
    {{cod_servico}}
</select>
```
Saída:
```
<select id="input_codigoServico" class="form-control" required>
    <option value='701'>701 - INDENIZAÇÕES</option>
    <option value='702'>702 - INDENIZAÇÕES IMOVEIS</option>
    <option value='703'>703 - INDENIZAÇÕES GERAIS</option>
    <option value='704'>704 - INDENIZAÇÕES IMORAIS</option>
</select>
```

- Evite modificar arquivos como o pagtesouro.php ou o arquivo pagtesouro.html, se você realmente não sabe o que esta fazendo
- Dentro do arquivo pagtesouro.php existe uma variável chamada DEBUG, se ela estiver com o valor de "true", o endereço que será utilizado para as requisições será "https://valpagtesouro.tesouro.gov.br" (ambiente de homologação), sendo utilizado o endereço "https://pagtesouro.tesouro.gov.br" para o ambiente de produção quando a variável estiver setada como "false".


- Procure realmente ler as orientações e TENTE de verdade fazer o processo sozinho, vai por mim, não é tão complicado assim, tente entender os problemas que surgirem e em caso de verdadeiros Bugs informe-os aqui na plataforma no menu "ISSUES" ou em https://github.com/bitts/PagTesouro/issues relate o problema, anexe imagens, tente ser o mais explicativo possível no relato de seu problema ou dificuldade, afinal você é uma pessoa instruída (acredito eu) se não quer virar motivo de palhaçadas, procure não agir como um palhaço, o objetivo aqui é ajudar e não fazer o trabalho de ninguém. Quando você me importuna ou me aluga para fazer o seu trabalho, na verdade você me desestimula a ter esse tipo de iniciativa de desenvolver soluções de forma gratuita para todos.