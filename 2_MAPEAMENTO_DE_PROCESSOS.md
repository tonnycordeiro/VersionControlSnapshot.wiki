<p><strong>Configura&ccedil;&otilde;es no App.config:</strong></p>
<p>&lt;setting name="ProcessCommandLinePropertiesSource_FilePath" serializeAs="String"&gt;</p>
<p>&nbsp; &lt;value&gt;.\Configurations\ProcessCommandLinePropertiesSource.xml&lt;/value&gt;</p>
<p>&lt;/setting&gt;</p>
<p>Obs: Caso o valor seja deixado em branco (&lt;value&gt;&lt;/value&gt;), n&atilde;o ser&atilde;o criados arquivos a partir do respectivo gerador de arquivos.</p>
<p>&nbsp;</p>
<p>&lt;setting name="GenerateCADParametersForAllSetNames" serializeAs="String"&gt;</p>
<p>&nbsp; &lt;value&gt;True&lt;/value&gt;</p>
<p>&lt;/setting&gt;</p>
<p>Obs: Valores poss&iacute;veis: &ldquo;<em>True</em>&rdquo; ou &ldquo;<em>False</em>&rdquo;. Caso seja &ldquo;<em>True</em>&rdquo; os &ldquo;set names&rdquo; definidos no arquivo &ldquo;cfg_param_unload_data_template.ctl&rdquo; ser&atilde;o substitu&iacute;dos por todos os &ldquo;set names&rdquo; do cliente.</p>
<p><strong>Exemplo:</strong></p>
<p>&lt;ProcessCommandLinePorperties&gt;</p>
<p>&nbsp; &lt;ProcessCommandLinePopertyItem&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;ProcessFileName&gt;regedit.exe&lt;/ProcessFileName&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;ProcessArguments&gt;/e "[TARGET_FOLDER_FULL_PATH]\REG_NAME.reg" "HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Example"&lt;/ProcessArguments&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;TargetFolder&gt;CAD\WIN_REGISTRY&lt;/TargetFolder&gt;</p>
<p>&nbsp; &lt;/ProcessCommandLinePopertyItem&gt;</p>
<p>&lt;/ProcessCommandLinePorperties&gt;</p>
<p><em>ProcessFileName</em>: Nome ou endere&ccedil;o completo do arquivo execut&aacute;vel.</p>
<p><em>ProcessArguments</em>: Argumentos a serem passados ao processo.</p>
<p><em>TargetFolder</em>: Pasta de destino dos arquivos a serem gerados.</p>
<p>&nbsp;</p>
<p><strong>Substitui&ccedil;&otilde;es autom&aacute;ticas de textos:</strong></p>
<p>O trecho "[TARGET_FOLDER_FULL_PATH]&rdquo; passado como argumento &eacute; substitu&iacute;do pelo endere&ccedil;o de destino padr&atilde;o (&ldquo;<em>TempRepositoryPathToCurrentFiles</em>&rdquo;).</p>