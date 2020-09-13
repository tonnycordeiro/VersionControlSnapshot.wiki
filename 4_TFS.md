<p><strong>Configura&ccedil;&otilde;es no App.config:</strong></p>
<p>Configura&ccedil;&otilde;es referentes &agrave;s <strong>credenciais de acesso ao TFS</strong>:</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;setting name="TfsUserName" serializeAs="String"&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;value&gt;DOMINIO\user-name&lt;/value&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/setting&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;setting name="TfsPassword" serializeAs="String"&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;value&gt;123456789&lt;/value&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/setting&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;setting name="TfsOwner" serializeAs="String"&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;value&gt;tfs-owner&lt;/value&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/setting&gt;</p>
<p>&nbsp;</p>
<p>Obs: Esse ser&aacute; o usu&aacute;rio padr&atilde;o que ser&aacute; utilizado em todos os clientes</p>
<p>&nbsp;</p>
<p>Configura&ccedil;&otilde;es referentes aos <strong>mapeamentos dos reposit&oacute;rios</strong>:</p>
<p>&nbsp;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;setting name="CollectionURI" serializeAs="String"&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;value&gt;http://197.12.113.20:8080/tfs/companycollection&lt;/value&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/setting&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;setting name="WorkspaceName" serializeAs="String"&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;value&gt;WORKSPACE-NAME&lt;/value&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/setting&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;setting name="ServerRepositoryPath" serializeAs="String"&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;value&gt;$/CLIENT1/SNAPSHOT&lt;/value&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/setting&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;setting name="LocalRepositoryPath" serializeAs="String"&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;value&gt;D:\SNAPSHOT\FILES&lt;/value&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/setting&gt;</p>
<p>&nbsp;</p>
<p>Obs: Caso o espa&ccedil;o de trabalho (workspace) n&atilde;o exista, ser&aacute; criado um novo e ser&atilde;o feitos os mapeamentos dos reposit&oacute;rios local e remoto conforme configurado.</p>
<p>ATEN&Ccedil;&Atilde;O: Conceder permiss&atilde;o de escrita &agrave; pasta criada em &ldquo;LocalRepositoryPath&rdquo;</p>
<p>&nbsp;</p>
<p>Configura&ccedil;&otilde;es referentes ao <strong>CHECK-IN</strong>:</p>
<p>&nbsp;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;setting name="DownloadFilesFromTFS" serializeAs="String"&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;value&gt;True&lt;/value&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/setting&gt;</p>
<p>Obs: Valores poss&iacute;veis: &ldquo;True&rdquo; ou &ldquo;False&rdquo;. Quando &ldquo;True&rdquo;, diariamente &eacute; feito o download de todos os arquivos do TFS, substituindo o reposit&oacute;rio local. Recomenda-se manter essa op&ccedil;&atilde;o ativa (&ldquo;True&rdquo;), por&eacute;m ela &eacute; a a&ccedil;&atilde;o mais lenta do servi&ccedil;o, retardando bastante sua conclus&atilde;o. Sendo assim, essa op&ccedil;&atilde;o poder&aacute; ser desativada depois da segunda vez que o servi&ccedil;o for rodado, caso o reposit&oacute;rio n&atilde;o sofra por interven&ccedil;&otilde;es externas a esse servi&ccedil;o.</p>
<p>&nbsp;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;setting name="TempRepositoryPathToCurrentFiles" serializeAs="String"&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;value&gt;D:\SNAPSHOT\FILES-TEMP&lt;/value&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/setting&gt;</p>
<p>Obs: Essa pasta armazenar&aacute; todos os arquivos resultantes dos geradores de arquivos e servir&aacute; de base para atualiza&ccedil;&atilde;o do reposit&oacute;rio. Ou seja, se algum gerador de arquivos for desativado, seus respectivos arquivos ser&atilde;o exclu&iacute;dos do reposit&oacute;rio do TFS.</p>
<p>ATEN&Ccedil;&Atilde;O: Conceder permiss&atilde;o de escrita &agrave; pasta criada em &ldquo;TempRepositoryPathToCurrentFiles&rdquo;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;setting name="CheckInComment" serializeAs="String"&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;value&gt;Check-In autom&aacute;tico&lt;/value&gt;</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/setting&gt;</p>
<p>Obs: Mensagem padr&atilde;o agregada ao check-in. O servi&ccedil;o realiza a&ccedil;&otilde;es de check-in distintas para edi&ccedil;&atilde;o, adi&ccedil;&atilde;o ou exclus&atilde;o de arquivos, mantendo essa mensagem padr&atilde;o nos tr&ecirc;s casos.</p>
<p><strong>&nbsp;</strong></p>
<p><strong>CONDI&Ccedil;&Otilde;ES PARA ATUALIZA&Ccedil;&Atilde;O DE ARQUIVOS NO TFS</strong></p>
<p><strong>Configura&ccedil;&otilde;es no App.config:</strong></p>
<p>&lt;setting name="IgnoreFilesPathWords" serializeAs="String"&gt;</p>
<p>&nbsp; &lt;value&gt;rdDataCache|rdDownload&lt;/value&gt;</p>
<p>&lt;/setting&gt;</p>
<p>Obs: Exclui todos os arquivos da pasta configurada em TempRepositoryPathToCurrentFiles que possuem as palavras separadas por &ldquo;|&rdquo; em seu caminho absoluto.</p>
<p>Ex: O arquivo &ldquo;SiteWeb\rdDataCache\whatever.txt&rdquo; ser&aacute; exclu&iacute;do por conter &ldquo;rdDataCache&rdquo; em seu caminho absoluto.</p>
<p>&nbsp;</p>
<p>&lt;setting name="DiffFilesAttributesMap_FilePath" serializeAs="String"&gt;</p>
<p>&nbsp; &lt;value&gt;.\Configurations\DiffFilesAttributesMap.xml&lt;/value&gt;</p>
<p>&lt;/setting&gt;</p>
<p>Obs: Caso o valor seja deixado em branco (&lt;value&gt;&lt;/value&gt;), o arquivo ser&aacute; enviado se houver alguma diferen&ccedil;a detectada pelo servi&ccedil;o do TFS.</p>
<p><strong>Exemplo:</strong></p>
<p>&lt;DiffFilesAttributes&gt;</p>
<p>&nbsp; &lt;DiffFilesAttributesItem&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;Path&gt;CAD\CADDBM\PARAMETERS&lt;/Path&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;FileTransferCondition&gt;IF_DIFF&lt;/FileTransferCondition&gt;</p>
<p>&nbsp;&nbsp;&nbsp; &lt;XmlDiffOptions&gt;IgnoreChildOrder|IgnoreNamespaces|IgnoreComments&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/XmlDiffOptions&gt;</p>
<p>&nbsp; &lt;/DiffFilesAttributesItem&gt;</p>
<p>&lt;/DiffFilesAttributes&gt;</p>
<p><em>Path</em>: Pasta cujos arquivos ser&atilde;o verificados</p>
<p>&nbsp;</p>
<p><em>FileTransferCondition</em>: Verifica se o arquivo ser&aacute; copiado baseado nas condi&ccedil;&otilde;es:</p>
<ul>
<li>IF_DIFF: compara a data da &uacute;ltima modifica&ccedil;&atilde;o</li>
<li>ALWAYS: substitui sempre</li>
<li>NEVER: nunca substitui (essa op&ccedil;&atilde;o pode ser utilizada para impedir que pastas indesejadas sejam enviados ao TFS)</li>
</ul>
<p>&nbsp;</p>
<p><em>XmlDiffOptions</em>: Depois da verifica&ccedil;&atilde;o se o arquivo dever&aacute; ser copiado atrav&eacute;s do valor definido em &ldquo;FileTransferCondition&rdquo;, os arquivos do tipo XML podem ser sujeitados a uma segunda verifica&ccedil;&atilde;o, escolhendo uma ou mais das op&ccedil;&otilde;es de compara&ccedil;&atilde;o a seguir.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<ul>
<li>IgnoreChildOrder: A ordem dos n&oacute;s filhos de cada elemento &eacute; ignorada quando VERDADEIRO. Quando essa op&ccedil;&atilde;o &eacute; selecionada, dois n&oacute;s com o mesmo valor que diferem apenas por sua posi&ccedil;&atilde;o entre os n&oacute;s filhos irm&atilde;os s&atilde;o tratados como os mesmos n&oacute;s.</li>
<li>IgnoreComments: Os coment&aacute;rios dos n&oacute;s n&atilde;o s&atilde;o comparados quando VERDADEIRO.</li>
<li>IgnoreDtd: A declara&ccedil;&atilde;o de tipo de documento (DTD) n&atilde;o &eacute; comparada quando VERDADEIRO.</li>
<li>IgnoreNamespaces: As &ldquo;URIs&rdquo; de namespace dos nomes de elemento e atributo n&atilde;o s&atilde;o comparados quando VERDADEIRO. Esta op&ccedil;&atilde;o tamb&eacute;m implica que os prefixos de nomes s&atilde;o ignorados. Quando essa op&ccedil;&atilde;o &eacute; selecionada, dois nomes com o mesmo nome local, mas com um URI e prefixo de namespace diferentes, s&atilde;o tratados como os mesmos nomes.</li>
<li>IgnorePI: As instru&ccedil;&otilde;es de processamento n&atilde;o s&atilde;o comparadas quando VERDADEIRO.</li>
<li>IgnorePrefixes: Os prefixos de nomes de elemento e atributo n&atilde;o s&atilde;o comparados quando VERDADEIRO. Quando essa op&ccedil;&atilde;o &eacute; selecionada, dois nomes que t&ecirc;m o mesmo nome local e URI de namespace, mas t&ecirc;m um prefixo diferente, s&atilde;o tratados como os mesmos nomes.</li>
<li>IgnoreWhitespace: Espa&ccedil;os brancos significativos n&atilde;o s&atilde;o comparados quando VERDADEIRO e todos os n&oacute;s de texto s&atilde;o normalizados descartando-se os caracteres de espa&ccedil;o em branco inicial e final (#x9, #x10, #x13, #x20) e substituindo as sequ&ecirc;ncias de caracteres de espa&ccedil;o em branco por um &uacute;nico caractere de espa&ccedil;o (#x20) simples.</li>
<li>IgnoreXmlDecl: A declara&ccedil;&atilde;o XML n&atilde;o &eacute; comparada quando VERDADEIRO.</li>
<li>None: Especifica que todas as op&ccedil;&otilde;es acima s&atilde;o FALSAS.</li>
</ul>
<p>&nbsp;</p>
<p>Caso seja escolhida mais de uma op&ccedil;&atilde;o, as mesmas dever&atilde;o ser separadas por &ldquo;|&rdquo;. Ex: IgnoreChildOrder|IgnoreNamespaces|IgnoreComments</p>
<p>Link da documenta&ccedil;&atilde;o oficial sobre a &ldquo;enumeration&rdquo; XmlDiffOptions (Microsoft XML Diff):</p>
<p><a href="https://documentation.help/Microsoft-XML-Diff/xmldiffpatch_xmldiffoptions_ref_1tsz.htm">https://documentation.help/Microsoft-XML-Diff/xmldiffpatch_xmldiffoptions_ref_1tsz.htm</a></p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>Aten&ccedil;&atilde;o: Utilizar &ldquo;<em>IgnoreComments</em>&rdquo; na pasta de destino dos arquivos que guardam a configura&ccedil;&atilde;o do CADDBM &eacute; uma boa pr&aacute;tica, uma vez que cada vez que o processo cfg_param_utility_console.exe &eacute; executado s&atilde;o criados arquivos XML com a data de cria&ccedil;&atilde;o registrada em coment&aacute;rios.</p>
<p>&lt;Path&gt;PARAMETERS&lt;/Path&gt;</p>
<p>&lt;FileTransferCondition&gt;IF_DIFF&lt;/FileTransferCondition&gt;</p>
<p>&lt;XmlDiffOptions&gt;IgnoreChildOrder|IgnoreNamespaces|IgnoreComments&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/XmlDiffOptions&gt;</p>
<p>&nbsp;</p>