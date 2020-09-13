<p><strong>Configura&ccedil;&otilde;es no App.config:</strong></p>
<p>&lt;setting name="MapFolderPropertiesSource_FilePath" serializeAs="String"&gt;</p>
<p>&nbsp; &lt;value&gt;.\Configurations\MapFolderPropertiesSource.xml&lt;/value&gt;</p>
<p>&lt;/setting&gt;</p>
<p>&nbsp;</p>
<p>&lt;setting name="NetworkPathAccessSettings_FilePath" serializeAs="String"&gt;</p>
<p>&nbsp; &lt;value&gt;.\Configurations\NetworkPathAccessSettings.xml&lt;/value&gt;</p>
<p>&lt;/setting&gt;</p>
<p>Obs: Caso o valor seja deixado em branco (&lt;value&gt;&lt;/value&gt;), n&atilde;o ser&atilde;o criados arquivos a partir do respectivo gerador de arquivos.</p>
<p><strong>Exemplo:</strong></p>
<p>&lt;MapFolderProperties&gt;</p>
<p>&nbsp; &lt;MapFolderPopertyItem&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;Source&gt;\\10.10.215.114\c$\Inetpub\wwwroot\Site&lt;/Source&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;TargetFolder&gt;PainelControle&lt;/TargetFolder&gt;</p>
<p>&nbsp; &lt;/MapFolderPopertyItem&gt;</p>
<p>&nbsp; &lt;MapFolderPopertyItem&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;Source&gt;C:\inetpub\wwwroot\PortalWeb&lt;/Source&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;TargetFolder&gt;SPortal&lt;/TargetFolder&gt;</p>
<p>&nbsp; &lt;/MapFolderPopertyItem&gt;</p>
<p>&lt;/MapFolderProperties&gt;</p>
<p><em>Source:</em> Endere&ccedil;o completo (full path) no servidor ou na rede que cont&eacute;m todos os arquivos a serem copiados.</p>
<p><em>TargetFolder:</em> Pasta de destino dos arquivos a serem gerados.</p>
<p><strong>Observa&ccedil;&otilde;es:</strong></p>
<p>Caso haja mapeamentos de pastas na rede, os dados de autentica&ccedil;&atilde;o de usu&aacute;rios devem ser informados no arquivo &ldquo;NetworkPathAccessSettings.xml&rdquo;, conforme exemplo:</p>
<p>&lt;NetworkPathAccessSettings&gt;</p>
<p>&nbsp; &lt;NetworkPathAccessItem&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;NetAddress&gt;10.10.215.114&lt;/NetAddress&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;NetUser&gt;Administrator&lt;/NetUser&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;NetPassword&gt;123456&lt;/NetPassword&gt;</p>
<p>&nbsp; &lt;/NetworkPathAccessItem&gt;</p>
<p>&lt;/NetworkPathAccessSettings&gt;</p>
<p><em>NetAddress</em>: IP ou nome do servidor na rede.</p>
<p><em>NetUser</em>: Nome do usu&aacute;rio para autentica&ccedil;&atilde;o.</p>
<p><em>NetPassword</em>: Senha do usu&aacute;rio para autentica&ccedil;&atilde;o.</p>
<p>&nbsp;</p>