# PTZ-CCU

Controle de câmeras PTZ pela rede, para Windows. Até 10 câmeras, com ajuste de imagem, movimento, presets e auto-tracking. Interface em português.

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

## Câmeras

Funciona por **VISCA IP** (NEOiD, Telycam e outras marcas) e **ONVIF**. Só aparece na tela o que a câmera aceita.

**Situação dos testes:** uma versão anterior foi usada com câmeras NEOiD reais. As melhorias desta versão e as outras marcas foram testadas só com câmeras simuladas. Teste com as suas câmeras fora do ar antes de usar num evento.

## Instalar

1. Baixe `PTZ-CCU-Setup` em [versões](../../releases/latest) e execute. Não pede administrador.
2. O instalador não tem certificado pago, então o Windows pode mostrar "O Windows protegeu o computador". Confira se baixou desta página, clique em **Mais informações** e em **Executar assim mesmo**.
3. Na primeira abertura, o tutorial mostra cada tela.

Requer Windows 10 (2004 ou mais novo) ou Windows 11, 64 bits.

## Atualizar

Em **CONEXÕES > ATUALIZAÇÃO**, clique em **Verificar atualização** e depois em **Atualizar agora**. O programa baixa, instala e abre de novo; câmeras e perfis continuam cadastrados. Ele só acessa a internet quando você clica.

## Licença

Uso gratuito. O programa é fornecido como está, sem garantia. O código-fonte não está nesta página. As licenças dos componentes de terceiros ficam na pasta `app\licencas` da instalação.

## Inspiração e marcas

A tela CCU GERAL foi inspirada no controle de câmeras do ATEM Software Control, da Blackmagic Design: uma coluna por câmera, a roda de cor com Lift, Gamma e Gain, o controle de íris e preto no centro, e a cor do tally em cada câmera. A escolha foi de propósito, para quem já opera um ATEM se sentir em casa. Os controles foram programados do zero e adaptados ao que as câmeras PTZ aceitam.

O PTZ-CCU é um projeto independente, sem vínculo, patrocínio ou aprovação da Blackmagic Design. Blackmagic Design e ATEM são marcas da Blackmagic Design Pty. Ltd. As demais marcas citadas pertencem aos seus donos.

## Quem fez

Arthur Lima, engenharia de eventos e transmissões ao vivo. Instagram: [@arthurlimahd](https://www.instagram.com/arthurlimahd)

Dúvidas, defeitos e sugestões: abra uma [issue](../../issues) e diga a marca e o modelo da câmera.
