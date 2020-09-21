<p><strong>Configura&ccedil;&otilde;es no App.config:</strong></p>

```XML
<setting name="ProcessCommandLinePropertiesSource_FilePath" serializeAs="String">
  <value>.\Configurations\ProcessCommandLinePropertiesSource.xml</value>
</setting>
```

<p>Obs: Caso o valor seja deixado em branco (&lt;value&gt;&lt;/value&gt;), n&atilde;o ser&atilde;o criados arquivos a partir do respectivo gerador de arquivos.</p>
<p>&nbsp;</p>

```XML
<setting name="GenerateCADParametersForAllSetNames" serializeAs="String">
  <value>True</value>
</setting>
```

<p>Obs: Valores poss&iacute;veis: &ldquo;<em>True</em>&rdquo; ou &ldquo;<em>False</em>&rdquo;. Caso seja &ldquo;<em>True</em>&rdquo; os &ldquo;set names&rdquo; definidos no arquivo &ldquo;cfg_param_unload_data_template.ctl&rdquo; ser&atilde;o substitu&iacute;dos por todos os &ldquo;set names&rdquo; do cliente.</p>
<p><strong>Exemplo:</strong></p>

```XML
<ProcessCommandLinePorperties>
  <ProcessCommandLinePopertyItem>
    <ProcessFileName>regedit.exe</ProcessFileName>
    <ProcessArguments>/e "[TARGET_FOLDER_FULL_PATH]\REG_NAME.reg" "HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Example"</ProcessArguments>
    <TargetFolder>CAD\WIN_REGISTRY</TargetFolder>
  </ProcessCommandLinePopertyItem>
</ProcessCommandLinePorperties>
```
>_ProcessFileName_: Nome ou endereço completo do arquivo executável.
><br/>_ProcessArguments_: Argumentos a serem passados ao processo.
><br/>_TargetFolder_: Pasta de destino dos arquivos a serem gerados. 

<p>&nbsp;</p>
<p><strong>Substitui&ccedil;&otilde;es autom&aacute;ticas de textos:</strong></p>
<p>O trecho "[TARGET_FOLDER_FULL_PATH]&rdquo; passado como argumento &eacute; substitu&iacute;do pelo endere&ccedil;o de destino padr&atilde;o (&ldquo;<em>TempRepositoryPathToCurrentFiles</em>&rdquo;).</p>