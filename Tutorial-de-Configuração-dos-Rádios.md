# Tutorial de Configuração dos Rádios Ubiquiti

Antes de começar conecte as antenas aos rádios. Se os rádios não estiverem muito próximos eles não serão capazes de conectar sem antenas.

Um dos rádios deve ser configurado como Access Point e o outro como Station.

## Configurações que devem ser feitas nos dois rádios:

Acessar: 192.168.1.20 (endereço de ip padrão dos rádios)

Login (padrão): ubnt<br/>
Senha (padrão): ubnt

Altere a senha do usuário padrão.

Acesse a aba SYSTEM, clique no icone da chave que está ao lado do campo Administrator User Name.
Em Current Password digite a senha atual (ubnt). Digite a nova senha em New Password. Utilize a senha: **espeleo**

Clique em Change no fim da página.<br/>
Uma barra azul aparecerá logo abaixo das abas, clique em Apply para aplicar as modificações feitas.

## Configurando o Access Point:

Acesse a aba WIRELESS<br/>
Em Wireless Mode selecione **Access Point**

Clique em Change no fim da página.<br/>
Uma barra azul aparecerá logo abaixo das abas, clique em Apply para aplicar as modificações feitas.


## Configurando o Station:
Acesse a aba NETWORK <br/>
Altere o campo IP Address para 192.168.1.21 

Acesse a aba WIRELESS <br/>
Clique em Change no fim da página. <br/>
Em Wireless Mode selecione **Station**.

Clique em Change no fim da página.<br/>
Uma barra azul aparecerá logo abaixo das abas, clique em Apply para aplicar as modificações feitas.


***

Após essas configurações os rádios devem se conectar automaticamente, pois o SSID da rede do Access Point é o mesmo configurado no Station e não possui senha. Caso não eles ainda não estejam se comunicando, faça o seguinte:

No rádio configurado como station acesse a aba WIRELESS.<br/>
Ao lado do campo SSID clique em Select. Na janela que será aberta, selecione o AP correto para conexãoe clique em **Lock to AP**.

**Atenção: As configurações só são salvas após clicar em Apply**



