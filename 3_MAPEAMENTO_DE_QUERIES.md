<p><strong>Configura&ccedil;&otilde;es no App.config:</strong></p>

```XML
<setting name="SqlPropertiesSource_FilePath" serializeAs="String">
  <value>.\Configurations\SqlPropertiesSource.xml</value>
</setting>
```

<p>Obs: Caso o valor seja deixado em branco (&lt;value&gt;&lt;/value&gt;), n&atilde;o ser&atilde;o criados arquivos a partir do respectivo gerador de arquivos.</p>
<p>Exemplo:</p>

```XML
<SqlProperties>
  <SqlPropertyItem>
    <SQL>SELECT ID, NAME FROM PRODUCT</SQL>
    <TargetFolder> SQL</TargetFolder>
    <FileName>Product.xml</FileName>
    <ConectionName>MAIN</ConectionName>
  </SqlPropertyItem>
</SqlProperties> 
```

><p><em>SQL</em>: Consulta SQL (Query) a ser executada no banco de dados</p>
><p>FileName: Nome do arquivo que ser&aacute; criado com os resultados da consulta convertido em XML.</p>
><p><em>TargetFolder</em>: Pasta de destino dos arquivos a serem gerados.</p>
><p><em>ConectionName</em>: Nome da conex&atilde;o de acordo com as conex&otilde;es configuradas em &ldquo;connectionStrings&rdquo; do &ldquo;.config&rdquo; do servi&ccedil;o.</p>