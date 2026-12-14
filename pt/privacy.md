---
title: Política de Privacidade do Meu Alarme
lang: pt
---

# Política de Privacidade do Alarm Clock: Wake Up Game

*Esta é uma tradução. Se ela divergir da [versão em inglês](../privacy), prevalece a versão em inglês.*

Data de vigência: 2026-12-14

Esta política explica como o Alarm Clock: Wake Up Game (exibido como "Meu Alarme" na sua Tela de Início, o "App"), desenvolvido por Stanislau Malchanau ("nós"), trata as suas informações. Resumindo: **não coletamos, não vendemos e não compartilhamos os seus dados pessoais. Seus alarmes, suas manhãs e as fotos das suas missões ficam no seu iPhone (e no seu próprio iCloud, se você o usar). Não mantemos nenhum servidor para o App. As fotos das missões nunca são guardadas nem enviadas para lugar nenhum; no seu iPhone ficam só uma pequena impressão digital da imagem e uma miniatura.**

## 1. Dados que o App guarda

O App guarda no seu dispositivo: seus alarmes (horário, dias, nome, missão e a dificuldade dela, ajustes da checagem de despertar, da soneca e dos alarmes extras), suas manhãs (quando um alarme tocou, quando a missão dele foi concluída, quantos toques foram precisos, se a checagem de despertar foi aprovada e o resultado da manhã), suas sonecas com fones (início, horário de despertar, som e como terminaram), as referências de missão que você configurar (veja a seção 4), as respostas que você escolheu na história da primeira abertura (o que atrapalha o seu despertar, o horário, a missão) e os seus ajustes (hora de dormir, música, sons, vibração).

## 2. Alarmes (AlarmKit)

Os alarmes tocam pelo AlarmKit da Apple, o próprio serviço de alarmes do sistema, então tocam mesmo com o App fechado, no silencioso e em Foco. O App passa ao iOS só o que um alarme precisa: horário, dias, título e som. O AlarmKit os guarda no seu iPhone de acordo com a Política de Privacidade da Apple (https://www.apple.com/legal/privacy/). Você pode permitir ou interromper isso a qualquer momento em Ajustes do iOS > Meu Alarme.

## 3. Movimento

As missões Passos, Sacudir e Desenvolvimento militar leem os sensores de movimento do seu iPhone (Movimento e Preparo Físico, se você permitir para os passos) só enquanto uma missão está em andamento, para contá-la. Passos e movimentos não são salvos e nunca saem do seu dispositivo. O App não lê o app Saúde.

## 4. Câmera: missões de foto e código de barras

Se você escolher a missão de foto, de código de barras ou de luz, o App usa a câmera enquanto você a configura e enquanto a missão está em andamento. Quando você tira uma foto de referência (por exemplo, da sua pia ou da sua cafeteira), o App guarda só uma impressão digital numérica da imagem, feita no seu iPhone pelo framework Vision da Apple, e uma pequena miniatura para você reconhecê-la; a foto em si não é guardada. Uma missão de código de barras guarda o texto do código. Durante uma missão, as imagens da câmera são comparadas no seu iPhone e descartadas na hora. Nada da câmera é enviado a nós, às estatísticas, ao iCloud ou a qualquer outra pessoa. O App não lê a sua fototeca.

## 5. Soneca com fones

Na "Soneca com fones", o App toca um som para dormir e o som de despertar nos seus fones enquanto roda em segundo plano, e observa apenas se os fones estão conectados, para nunca tocar pelo alto-falante. Caso os fones não estejam mais lá, um alarme extra do AlarmKit fica marcado para alguns minutos depois. O App não grava som e não usa o microfone.

## 6. iCloud

Se você tiver iniciado sessão no iCloud, o App pode sincronizar seus alarmes, manhãs, sonecas com fones e ajustes pelo CloudKit da Apple, no banco de dados privado da sua própria conta do iCloud, para que estejam nos seus outros dispositivos e num celular novo. Cada registro leva um identificador aleatório do iPhone em que foi criado (o App o cria e o guarda só naquele iPhone), para que um alarme toque só no iPhone onde foi criado e uma manhã conte uma vez só. As referências de missão (seção 4) nunca são sincronizadas. Não podemos ver nem ler os seus dados do iCloud. Quando algo muda, o serviço de notificações push da Apple pode acordar o App para buscar a mudança; essa notificação não leva nenhum dado seu.

## 7. Notificações, widgets e Atividades ao Vivo

As notificações, os widgets e as Atividades ao Vivo (por exemplo, uma contagem regressiva até o próximo toque ou a missão que espera) são criados no seu iPhone a partir dos dados do App. Nada é enviado a um servidor para eles.

## 8. Compras

As assinaturas são vendidas e processadas pela Apple por meio da App Store. Não recebemos seus dados de pagamento. A Apple informa ao App se a sua assinatura está ativa, qual plano você escolheu e o preço dele, se a renovação está ativada e se há uma oferta disponível para a sua Conta Apple; a seção 9 explica o que disso vai para as nossas estatísticas de uso.

## 9. Estatísticas de uso e relatórios de falhas

Para saber quais recursos ajudam e onde o App atrapalha, o App envia sinais de uso anônimos ao TelemetryDeck, um serviço de estatísticas da TelemetryDeck GmbH (Augsburgo, Alemanha) com servidores na UE. O código dele é o único código do App que não vem da Apple nem de nós. Um sinal nomeia uma ação no App: por exemplo, que uma etapa da primeira abertura foi concluída e qual das respostas de múltipla escolha foi escolhida (o que atrapalha o despertar, o tipo e a dificuldade da missão, se o alarme de teste tocou ou foi recusado), que um alarme foi definido (o tipo da missão e se a checagem de despertar está ativada), que uma missão foi concluída, que uma folha ou uma dica foi aberta, que a tela de assinatura ou uma oferta foi exibida, um plano escolhido, ou que uma assinatura foi iniciada, renovada, restaurada, encerrada ou reembolsada, que o App pediu uma avaliação, ou, como um código de erro curto, que algo não funcionou, por exemplo a App Store que não respondeu. Ele vem com um horário arredondado para a hora e informações técnicas gerais: as versões do App e do iOS, o modelo do dispositivo, o idioma, a região e o fuso horário, e ajustes de tela e acessibilidade como o modo escuro ou o tamanho do texto. Quando uma assinatura começa ou é renovada, o sinal também leva o plano, o preço convertido em dólares americanos, a moeda e o país da sua App Store.

Um sinal nunca contém os horários dos seus alarmes, os nomes deles, os seus horários de despertar, nada da câmera ou dos sensores de movimento, nem o seu nome, e-mail, Conta Apple ou localização. A sua instalação é identificada apenas por um identificador aleatório que o App mistura com um salt e transforma em hash antes do envio, de modo que os sinais não podem ser ligados a você nem seguidos entre apps. O TelemetryDeck não guarda endereços IP e não usa cookies. Olhamos esses sinais só como estatística para melhorar o App; não os vendemos, não os compartilhamos com anunciantes e não os usamos para rastrear você. O App não contém código de anúncios ou de rastreamento e não rastreia você em outros apps ou sites.

Além disso, se você optar por compartilhar análises com desenvolvedores de apps em Ajustes do iOS > Privacidade e Segurança > Análise e Melhorias, a Apple pode nos fornecer estatísticas de uso e relatórios de falhas agregados e anônimos. Eles não identificam você.

## 10. Game Center

Se você tiver iniciado sessão no Game Center, as conquistas por manhãs levantadas, semanas boas e sonecas com fones são enviadas ao Game Center da Apple na sua conta do Game Center e tratadas de acordo com a Política de Privacidade da Apple. Uma conquista diz apenas que uma meta foi alcançada; nenhum horário de despertar é enviado, e não há placares. Não recebemos a sua identidade do Game Center.

## 11. O que o App não faz

O App não monitora nem diagnostica o seu sono e não lê a sua localização, os seus contatos, a sua fototeca, o seu microfone ou o app Saúde. Ele não tem conta, login, anúncios, chat nem feed público.

## 12. Crianças

O App não se destina a crianças menores de 13 anos e não coleta conscientemente informações pessoais de ninguém, incluindo crianças menores de 13 anos (ou a idade equivalente no seu país). Tudo o que uma pessoa insere fica no dispositivo dela e no próprio iCloud dela.

## 13. Retenção e exclusão de dados

Os dados ficam enquanto você os mantiver. Você pode apagar um alarme ou uma referência de missão no App a qualquer momento. Você pode apagar tudo o que o App guarda apagando o App, e os dados dele no iCloud em Ajustes do iOS > [seu nome] > iCloud > Gerenciar Armazenamento da Conta > Meu Alarme. Como não temos nenhuma cópia, não há mais nada para apagarmos. Os sinais de uso são anônimos e não podem ser associados a você, então não existe nenhum registro pessoal deles para consultar ou apagar.

## 14. Seus direitos

Dependendo de onde você mora (por exemplo, pelo RGPD na UE, pelo UK GDPR, pela CCPA/CPRA na Califórnia, pela APPI no Japão, pela PIPA na Coreia ou pela LGPD no Brasil), você pode ter o direito de acessar, corrigir, excluir e portar os seus dados pessoais, e de se opor ao tratamento deles ou restringi-lo. Como não guardamos os seus dados, você pode exercer esses direitos diretamente no seu dispositivo e no iCloud, como descrito acima. Você também pode nos escrever com qualquer pedido ou dúvida, e pode reclamar à autoridade de proteção de dados do seu país.

Não vendemos nem compartilhamos informações pessoais conforme definido pela CCPA/CPRA.

## 15. Alterações

Se esta política mudar, atualizaremos a data acima e, em caso de mudanças relevantes, avisaremos você no App.

## 16. Contato

Stanislau Malchanau, Belarus
E-mail: 7tam.official@gmail.com
