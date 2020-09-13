<p><strong>Configura&ccedil;&otilde;es no App.config:</strong></p>
<p>&lt;setting name="SqlPropertiesSource_FilePath" serializeAs="String"&gt;</p>
<p>&nbsp; &lt;value&gt;.\Configurations\SqlPropertiesSource.xml&lt;/value&gt;</p>
<p>&lt;/setting&gt;</p>
<p>Obs: Caso o valor seja deixado em branco (&lt;value&gt;&lt;/value&gt;), n&atilde;o ser&atilde;o criados arquivos a partir do respectivo gerador de arquivos.</p>
<p>Exemplo:</p>
<p>&lt;SqlProperties&gt;</p>
<p>&nbsp; &lt;SqlPropertyItem&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;SQL&gt;SELECT ID, NAME FROM PRODUCT&lt;/SQL&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;TargetFolder&gt; SQL&lt;/TargetFolder&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;FileName&gt;Product.xml&lt;/FileName&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;ConectionName&gt;MAIN&lt;/ConectionName&gt;</p>
<p>&nbsp; &lt;/SqlPropertyItem&gt;</p>
<p>&lt;/SqlProperties&gt;&nbsp;</p>
<p><em>SQL</em>: Consulta SQL (Query) a ser executada no banco de dados</p>
<p>FileName: Nome do arquivo que ser&aacute; criado com os resultados da consulta convertido em XML.</p>
<p><em>TargetFolder</em>: Pasta de destino dos arquivos a serem gerados.</p>
<p><em>ConectionName</em>: Nome da conex&atilde;o de acordo com as conex&otilde;es configuradas em &ldquo;connectionStrings&rdquo; do &ldquo;.config&rdquo; do servi&ccedil;o.</p>