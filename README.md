# PTZ-CCU

**Português** · [English](#english)

Controle de câmeras PTZ pela rede, para Windows. Até 10 câmeras, com ajuste de imagem, movimento, presets, auto-tracking e tally no celular. Programa em português e inglês.

### [⬇ Baixar a versão mais recente](../../releases/latest)

![CCU GERAL](ccu-geral.png)

## Por que existe

O PTZ-CCU nasceu da rotina de eventos e transmissões ao vivo. Com várias câmeras PTZ, é preciso mover, acertar a cor e igualar a imagem de todas em pouco tempo, e muitas vezes cada marca tem o seu próprio controle. A ideia foi juntar tudo numa tela só e deixar o programa gratuito, para ajudar também quem usa câmeras PTZ no dia a dia.

## O que faz

- **PTZ**: joystick, zoom, foco, presets, íris, gain, shutter e branco em Kelvin de cada câmera.
- **MASTER PTZ**: ajusta várias câmeras juntas e confere se todas chegaram ao mesmo valor.
- **AUTO-TRACKING**: segue a pessoa ou o objeto escolhido, ou enquadra um grupo. Roda no próprio computador, sem internet e sem placa de vídeo dedicada.
- **CCU GERAL**: todas as câmeras lado a lado, com roda de cor, íris e zoom.
- **Tablet**: controle pelo navegador na rede local, com PIN.
- **Idiomas**: português e inglês. Escolha na primeira abertura ou em **CONEXÕES > IDIOMA / LANGUAGE**; muda na hora.
- **Tally no celular**: o operador abre um endereço no navegador, escolhe a entrada do ATEM e a tela inteira fica vermelha no ar e verde no preview. Não precisa instalar nada.
- **Tally do ATEM**: mostra qual câmera está no ar. Precisa do ATEM Software Control instalado.

![MASTER PTZ](master-ptz.png)

As imagens foram feitas com câmeras simuladas.

## Integração com o ATEM e o painel físico da Blackmagic

O PTZ-CCU faz a ponte entre a câmera PTZ e o controle de câmeras do ATEM. Com ela ligada, a PTZ pode ser ajustada pela página de câmeras do **ATEM Software Control** e por um **painel físico de câmera da Blackmagic** ligado ao mesmo switcher. O caminho inverso também vale: o que você muda no PTZ-CCU aparece no ATEM.

1. Em **CONEXÕES**, conecte o ATEM e escolha a **Entrada no ATEM** de cada câmera.
2. Ligue **Controle de câmera do ATEM ajusta as câmeras deste programa**. Essa opção vem desligada.
3. No ATEM ou no painel, escolha essa mesma entrada e ajuste.

**O que passa:** íris, gain, shutter, Kelvin, tint, branco automático, ND, preto geral, ganho de cor vermelho e azul, contraste, saturação, matiz e foco automático.

**O que não passa:** gamma e preto por cor, movimento, zoom, gravação e nitidez. O programa também nunca faz cortes no ATEM.

**Depende do modelo da câmera:** só funciona o que ela aceita pela rede. Uma câmera que não oferece íris ou Kelvin, por exemplo, não passa a ter esse ajuste no painel.

O computador com o PTZ-CCU precisa ficar ligado e com o programa aberto, com o ATEM Software Control instalado. Esta integração foi testada só com um ATEM simulado. Se você testar com um switcher e um painel reais, conte o resultado em uma [issue](../../issues).

O objetivo desta integração é só facilitar o uso no dia a dia de quem já trabalha com esses equipamentos.

## Câmeras

Funciona por **VISCA IP** (NEOiD, Telycam e outras marcas) e **ONVIF**. Só aparece na tela o que a câmera aceita.

**Situação dos testes:** uma versão anterior foi usada com câmeras NEOiD reais. As melhorias desta versão e as outras marcas foram testadas só com câmeras simuladas. Teste com as suas câmeras fora do ar antes de usar num evento.

## Instalar

1. Baixe `PTZ-CCU-Setup` em [versões](../../releases/latest) e execute. Não pede administrador.
2. O instalador não tem certificado pago, então o Windows pode mostrar "O Windows protegeu o computador". Confira se baixou desta página, clique em **Mais informações** e em **Executar assim mesmo**.
3. Na primeira abertura, escolha o idioma. Depois, o tutorial mostra cada tela.

Requer Windows 10 (2004 ou mais novo) ou Windows 11, 64 bits.

## Atualizar

Em **CONEXÕES > ATUALIZAÇÃO**, clique em **Verificar atualização** e depois em **Atualizar agora**. O programa baixa, instala e abre de novo; câmeras e perfis continuam cadastrados. Ele só acessa a internet quando você clica.

## Licença

Uso gratuito. O programa é fornecido como está, sem garantia. O código-fonte não está nesta página. As licenças dos componentes de terceiros ficam na pasta `app\licencas` da instalação.

## Inspiração e marcas

A tela CCU GERAL foi inspirada no controle de câmeras do ATEM Software Control, da Blackmagic Design: uma coluna por câmera, a roda de cor com Lift, Gamma e Gain, o controle de íris e preto no centro, e a cor do tally em cada câmera. A escolha foi de propósito, para quem já opera um ATEM se sentir em casa. Os controles foram programados do zero e adaptados ao que as câmeras PTZ aceitam.

O PTZ-CCU é um projeto independente, sem vínculo, patrocínio ou aprovação da Blackmagic Design. Blackmagic Design e ATEM são marcas da Blackmagic Design Pty. Ltd. As demais marcas citadas pertencem aos seus donos.

Mais uma vez: a minha intenção foi só integrar e ajudar as pessoas, facilitando o uso no dia a dia. Não é explorar, vender nem fazer uso comercial desta ferramenta.

## Quem fez

Arthur Lima, engenharia de eventos e transmissões ao vivo. Instagram: [@arthurlimahd](https://www.instagram.com/arthurlimahd)

Dúvidas, defeitos e sugestões: abra uma [issue](../../issues) e diga a marca e o modelo da câmera.

---

# English

PTZ camera control over the network, for Windows. Up to 10 cameras, with picture adjustment, movement, presets, auto-tracking and tally on your phone. The program speaks English and Portuguese.

### [⬇ Download the latest version](../../releases/latest)

## Why it exists

PTZ-CCU came out of day-to-day work in events and live broadcasts. With several PTZ cameras you have to move, color-correct and match them all in little time, and each brand often has its own controller. The idea was to bring everything into one screen and keep the program free, to help others who use PTZ cameras every day.

## What it does

- **PTZ**: joystick, zoom, focus, presets, iris, gain, shutter and Kelvin white for each camera.
- **MASTER PTZ**: adjusts several cameras together and checks that they all reached the same value.
- **AUTO-TRACKING**: follows the chosen person or object, or frames a group. It runs on your own computer, with no internet and no dedicated graphics card.
- **CCU OVERVIEW**: all cameras side by side, with color wheel, iris and zoom.
- **Tablet**: control from the browser on the local network, with a PIN.
- **Tally on your phone**: the operator opens an address in the browser, chooses the ATEM input, and the whole screen turns red on air and green in preview. Nothing to install.
- **ATEM tally**: shows which camera is on air. Requires ATEM Software Control installed.
- **Languages**: English and Portuguese. Choose the first time you open it, or in **CONNECTIONS > IDIOMA / LANGUAGE**; it changes at once.

The pictures above were made with simulated cameras.

## ATEM and Blackmagic physical panel integration

PTZ-CCU bridges the PTZ camera and ATEM camera control. With it on, the PTZ can be adjusted from the camera page of **ATEM Software Control** and from a **Blackmagic physical camera panel** connected to the same switcher. It also works the other way: what you change in PTZ-CCU appears on the ATEM.

1. In **CONNECTIONS**, connect the ATEM and choose the **ATEM input** of each camera.
2. Turn on **ATEM camera control adjusts the cameras in this program**. It is off by default.
3. On the ATEM or the panel, choose that same input and adjust.

**What goes through:** iris, gain, shutter, Kelvin, tint, automatic white, ND, master black, red and blue color gain, contrast, saturation, hue and automatic focus.

**What does not:** gamma and black by color, movement, zoom, recording and sharpness. The program also never cuts on the ATEM.

**It depends on the camera model:** only what the camera accepts over the network works. A camera that does not offer iris or Kelvin, for example, does not gain that control on the panel.

The computer running PTZ-CCU must stay on with the program open and ATEM Software Control installed. This integration was tested only with a simulated ATEM. If you try it with a real switcher and panel, tell us the result in an [issue](../../issues).

The only goal of this integration is to make daily work easier for people who already use this equipment.

## Cameras

It works over **VISCA IP** (NEOiD, Telycam and other brands) and **ONVIF**. Only what the camera accepts appears on screen.

**Testing status:** an earlier version was used with real NEOiD cameras. The improvements in this version and the other brands were tested only with simulated cameras. Test with your own cameras off air before using it at an event.

## Install

1. Download `PTZ-CCU-Setup` from [releases](../../releases/latest) and run it. It does not ask for administrator rights.
2. The installer has no paid certificate, so Windows may show "Windows protected your PC". Check that you downloaded it from this page, click **More info** and then **Run anyway**.
3. The first time you open it, choose the language. Then the tutorial shows each screen.

Requires Windows 10 (2004 or newer) or Windows 11, 64-bit.

## Update

In **CONNECTIONS > UPDATE**, click **Check for updates** and then **Update now**. The program downloads, installs and opens again; cameras and profiles are kept. It only uses the internet when you click.

## License

Free to use. The program is provided as is, without warranty. The source code is not on this page. Third-party component licenses are in the `app\licencas` folder of the installation.

## Inspiration and trademarks

The CCU OVERVIEW screen was inspired by the camera control in ATEM Software Control, by Blackmagic Design: one column per camera, the color wheel with Lift, Gamma and Gain, iris and black control in the center, and the tally color on each camera. This was on purpose, so that anyone who already runs an ATEM feels at home. The controls were programmed from scratch and adapted to what PTZ cameras accept.

PTZ-CCU is an independent project, with no link to, sponsorship by or approval from Blackmagic Design. Blackmagic Design and ATEM are trademarks of Blackmagic Design Pty. Ltd. Other trademarks belong to their owners.

Once again: my intention was only to integrate and to help people by making daily work easier. It is not to exploit, sell or make commercial use of this tool.

## Author

Arthur Lima, events and live broadcast engineering. Instagram: [@arthurlimahd](https://www.instagram.com/arthurlimahd)

Questions, bugs and suggestions: open an [issue](../../issues) and tell us the camera brand and model.
