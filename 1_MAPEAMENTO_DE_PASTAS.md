<p><strong>Configura&ccedil;&otilde;es no App.config:</strong></p>

```XML
<setting name="MapFolderPropertiesSource_FilePath" serializeAs="String">
  <value>.\Configurations\MapFolderPropertiesSource.xml</value>
</setting> 
 
<setting name="NetworkPathAccessSettings_FilePath" serializeAs="String">
  <value>.\Configurations\NetworkPathAccessSettings.xml</value>
</setting> 
```

<p>Obs: Caso o valor seja deixado em branco (&lt;value&gt;&lt;/value&gt;), n&atilde;o ser&atilde;o criados arquivos a partir do respectivo gerador de arquivos.</p>
<p><strong>Exemplo:</strong></p>


```XML
<MapFolderProperties>
  <MapFolderPopertyItem>
    <Source>\\10.10.215.114\c$\Inetpub\wwwroot\Site</Source>
    <TargetFolder>PainelControle</TargetFolder>
  </MapFolderPopertyItem>

  <MapFolderPopertyItem>
    <Source>C:\inetpub\wwwroot\PortalWeb</Source>
    <TargetFolder>SPortal</TargetFolder>
  </MapFolderPopertyItem>

</MapFolderProperties>
```

><p><em>Source:</em> Endere&ccedil;o completo (full path) no servidor ou na rede que cont&eacute;m todos os arquivos a serem copiados.</p>
><p><em>TargetFolder:</em> Pasta de destino dos arquivos a serem gerados.</p>

```XML
<NetworkPathAccessSettings>
  <NetworkPathAccessItem>
    <NetAddress>10.10.215.114</NetAddress>
    <NetUser>Administrator</NetUser>
    <NetPassword>123456</NetPassword>
  </NetworkPathAccessItem>
</NetworkPathAccessSettings>
```

><p><em>NetAddress</em>: IP ou nome do servidor na rede.</p>
><p><em>NetUser</em>: Nome do usu&aacute;rio para autentica&ccedil;&atilde;o.</p>
><p><em>NetPassword</em>: Senha do usu&aacute;rio para autentica&ccedil;&atilde;o.</p>
