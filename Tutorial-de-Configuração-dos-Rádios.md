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

Acesse a aba NETWORK <br/>
Altere o campo IP Address para 192.168.1.20 

![](https://user-images.githubusercontent.com/44046504/69885882-39bd1280-12be-11ea-9db5-0bcecc51367d.jpg)

Acesse a aba WIRELESS<br/>
Em Wireless Mode selecione **Access Point**

![](https://user-images.githubusercontent.com/44046504/69885891-46da0180-12be-11ea-981d-c1df7803964b.jpg)

Clique em Change no fim da página.<br/>
Uma barra azul aparecerá logo abaixo das abas, clique em Apply para aplicar as modificações feitas.


## Configurando o Station:
Acesse a aba NETWORK <br/>
Altere o campo IP Address para 192.168.1.21 

![](https://user-images.githubusercontent.com/44046504/69885833-e8148800-12bd-11ea-8f51-815e724c5bae.png)

Acesse a aba WIRELESS <br/>
Clique em Change no fim da página. <br/>
Em Wireless Mode selecione **Station**.


![station](https://user-images.githubusercontent.com/44046504/69885852-12fedc00-12be-11ea-9ab0-6203498abe02.jpg)

Clique em Change no fim da página.<br/>
Uma barra azul aparecerá logo abaixo das abas, clique em Apply para aplicar as modificações feitas.


***

Após essas configurações os rádios devem se conectar automaticamente, pois o SSID da rede do Access Point é o mesmo configurado no Station e não possui senha. Caso não eles ainda não estejam se comunicando, faça o seguinte:

No rádio configurado como station acesse a aba WIRELESS.<br/>
Ao lado do campo SSID clique em Select. Na janela que será aberta, selecione o AP correto para conexãoe clique em **Lock to AP**.

![](https://user-images.githubusercontent.com/44046504/69886913-30827480-12c3-11ea-887f-6a8795556692.jpg)


**Atenção: As configurações só são salvas após clicar em Apply**



