# Add-on RuFaS: otimizacao inteligente da dieta

> Roteiro para apresentacao comercial de aproximadamente 5 minutos.

## Slide 1 - A oportunidade (0:00-0:35)

**Frase de abertura:** "Hoje vamos mostrar uma forma de decidir a dieta da vaca com menos custo, mais estabilidade e melhor visibilidade sobre o que determina esse custo."

- A alimentacao pode representar mais de 50% do custo operacional de uma fazenda leiteira.
- O RuFaS ja simula toda a fazenda, mas formula a dieta com o SLSQP, um metodo nao linear que depende do ponto inicial e pode variar entre execucoes.
- A proposta deste projeto nao e substituir o RuFaS. E oferecer alternativas integradas ao simulador, sem modificar o codigo original.

**Mensagem comercial:** melhorar uma decisao diaria que impacta margem, previsibilidade e planejamento.

## Slide 2 - O que o sistema entrega (0:35-1:05)

**Mostrar a tela inicial da interface web e os tres modos.**

- **SLP - Programacao Linear Sequencial:** continua usando as proprias restricoes do RuFaS, mas substitui o SLSQP por solucoes lineares sucessivas.
- **SLSQP - RuFaS original:** mantem a linha de base do simulador para comparacao justa.
- **Modelo NRC 2001 em PuLP:** oferece uma formulacao linear classica, com energia, proteina, fibra, minerais e vitaminas.

**Mostrar tambem:**

- mais de 175 alimentos da biblioteca NASEM;
- calculo das exigencias pelo proprio RuFaS;
- importacao e exportacao de cenarios;
- comparacao, custo da dieta e IOFC.

**Mensagem comercial:** uma plataforma completa para formular, comparar e explicar a dieta.

## Slide 3 - Como funciona por baixo (1:05-1:35)

**Explicacao curta, sem entrar em formulas.**

- O projeto usa subclasse e injecao em tempo de execucao.
- A pasta `RufSas/RuFaS` nao foi alterada.
- Os dados de uma vaca passam pelas calculadoras NASEM do RuFaS.
- O modelo calcula a dieta pelo menor custo em kg de materia seca.
- O SLP lineariza as restricoes em torno de uma racao candidata, resolve com HiGHS e repete o processo ate encontrar uma solucao viavel.
- O modelo NRC usa PuLP/HiGHS e oferece diretamente os resultados economicos da analise linear.

**Mensagem comercial:** inovacao integrada ao sistema existente, com rastreabilidade e sem ruptura de tecnologia.

## Slide 4 - Demonstracao ao vivo (1:35-2:55)

**Comando para iniciar:**

```bash
.venv/bin/python -m addon_rufas.web
```

No navegador, abrir `http://127.0.0.1:5000`.

**Roteiro da demonstracao:**

1. Selecionar vaca em lactacao e informar peso, producao de leite e gordura.
2. Clicar em **Calcular exigencias NASEM**.
3. Manter os alimentos padrao ou importar um cenarios de `scenarios/precos/`.
4. Executar o modelo NRC e mostrar:
   - racao recomendada;
   - custo por vaca/dia;
   - IOFC;
   - restricoes no limite;
   - preco-sombra e custo reduzido.
5. Voltar ao SLP e comparar a racao e o custo.
6. Executar uma analise de sensibilidade, por exemplo, variar em 20% o preco da silagem de milho.

**Ponto a destacar:** a interface nao mostra apenas uma recomendacao. Ela informa quais alimentos entraram ou sairam, quanto o custo mudou e quais restricoes limitam a decisao.

## Slide 5 - Evidencia economica (2:55-3:50)

**Valores principais da validacao.**

- Foram comparadas 312 formulacoes pareadas em 8 fazendas construidas a partir de exemplos do proprio RuFaS.
- Os dois otimizadores obtiveram 100% de viabilidade.
- O SLP nunca ficou mais caro que o SLSQP com diferenca acima de 0,1%.
- Nas fazendas Midwest, o SLP ficou em media 0,05% mais barato na lactacao:
  - 100 vacas: R$ 577 por ano;
  - 1.000 vacas: R$ 5.326 por ano.
- Em um caso com exigencias mais altas, o SLSQP variou ate 3% entre 100 execucoes, enquanto o SLP permaneceu deterministico.

**Mensagem comercial:** a vantagem central nao e prometer uma reducao artificialmente alta. E reduzir incerteza e aumentar a previsibilidade da formulacao.

## Slide 6 - Sensibilidade: a diferenca pratica (3:50-4:25)

**Exemplo comercial com alimentos reais de Goias.**

- Com 35 kg de leite por vaca/dia, a dieta teve custo de R$ 19,73 e IOFC de R$ 74,84 no SLP.
- Aumentar ou diminuir o preco da silagem de milho em 20% mudou o custo em aproximadamente 10%.
- A variacao do farelo de soja chegou a 4,8% no SLP e 7,8% no NRC.
- Disponibilidade de calcario e sal baratos reduziu o custo em relacao ao cenarios sem esses alimentos.

**Mensagem ao produtor:** o sistema identifica onde vale negociar, quais ingredientes alteram a margem e quais limites nutricionais precisam ser atendidos.

## Slide 7 - Encerramento e proposta de valor (4:25-5:00)

**Resumo em tres palavras: decidir, comparar e antecipar.**

- **Decidir:** gerar uma dieta viavel ao menor custo.
- **Comparar:** medir o SLP, o NRC e o SLSQP nas mesmas entradas.
- **Antecipar:** calcular impactos de variacoes de preco e exigencia antes da compra.

**Fechamento:**

"O resultado nao depende apenas de encontrar uma formula barata hoje. Ele entrega um processo repetivel, transparente e pronto para comparar cenarios. Para uma fazenda, isso significa mais controle sobre a maior categoria de custo da dieta e uma ferramenta de apoio para negociacao e planejamento."

**Chamada final:** mostrar o repositorio, a documentacao e os cenarios de reproducao.
