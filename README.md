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

## Quem fez

Arthur Lima, engenharia de eventos e transmissões ao vivo. Instagram: [@arthurlimahd](https://www.instagram.com/arthurlimahd)

Dúvidas, defeitos e sugestões: abra uma [issue](../../issues) e diga a marca e o modelo da câmera.
