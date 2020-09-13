<p><strong>Cria&ccedil;&atilde;o de um novo gerador de arquivos:</strong></p>
<ul>
<li>Criar um &ldquo;file builder&rdquo;:
<ol>
<li>Criar uma classe que estende a classe abstrata &ldquo;Builders.FileBuilder&rdquo;.</li>
<li>Implementar o m&eacute;todo &ldquo;BuildFiles()&rdquo; na nova classe.</li>
</ol>
</li>
</ul>
<p>&nbsp;</p>
<ul>
<li>Criar uma &ldquo;factory&rdquo;:
<ol>
<li>Criar um arquivo XML de configura&ccedil;&atilde;o do novo Builder na pasta &ldquo;Configurations&rdquo;.</li>
<li>Habilitar a propriedade &ldquo;Copiar para Diret&oacute;rio de Sa&iacute;da&rdquo; do novo arquivo de configura&ccedil;&atilde;o para fazer a c&oacute;pia.</li>
<li>Criar uma classe que estende a classe abstrata &ldquo;Factories.FileBuilderFactory&rdquo; .</li>
<li>Implementar o m&eacute;todo &ldquo;CreateFileBuilder()&rdquo; na nova classe.</li>
<li>Adicionar a nova &ldquo;factory&rdquo; ao objeto FileBuilderManager instanciado na fun&ccedil;&atilde;o BuildFiles() da classe &ldquo;VersionControlSnapshot.Services.ServerRepositoryUpdaterService&rdquo;</li>
</ol>
</li>
</ul>
<p>&nbsp;</p>