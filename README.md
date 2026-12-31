# MongoDB Atlas: Replica Set and DR Visualizer

[Español](#español) · [English](#english) · [Português](#português)

---

## Español

Página interactiva para entender cómo funciona un replica set de MongoDB Atlas y comparar topologías de disaster recovery (DR). Puedes tirar nodos o regiones completas, ver qué pasa con la aplicación y exportar en PDF la comparativa y un manual de operación de DR.

Todo es una simulación en el navegador: no se conecta a ningún clúster.

### Cómo abrirla

1. Descarga `index.html` o clona el repositorio.
2. Abre `index.html` en un navegador moderno.

No hay nada que instalar. La página está en un solo archivo y solo necesita internet para abrir los enlaces a la documentación.

### Recorrido sugerido

1. **Replica set:** repasa la teoría y arma un clúster de 3, 5 o 7 nodos electables en una, dos o tres regiones de Azure, AWS o GCP. Incluye escenas como la caída del primario, la pérdida de mayoría, un rolling upgrade y el escalado en línea.
2. **Las cuatro topologías de DR:** elige un escenario y sigue los pasos numerados de cada una.
   - 5 electables en 3 regiones (2+2+1)
   - 3 electables en 2 regiones (2+1), con opción de sumar 2 read-only (RO)
   - 5 electables en 2 regiones (3+2), con opción de sumar 2 read-only (RO)
   - 2 clústeres replicados, con 3 electables en cada uno
3. **Comparativa:** marca las prioridades del negocio, revisa qué topología las cumple mejor y guarda el resultado como PDF.

### Controles

| Acción | Qué hace |
| --- | --- |
| Escenario | **Caída real** tira la región primaria. **Ejercicio controlado** mueve producción a DR con las dos regiones disponibles. **Prueba aislada** solo aplica a los 2 clústeres |
| Read-only (RO) en DR | En las opciones de dos regiones, agrega 2 nodos read-only para comparar |
| Exportar procedimiento como PDF | Genera el manual de operación de DR de la topología en pantalla |
| Guardar como PDF | En la Comparativa, guarda las prioridades marcadas y la tabla completa |
| Clic en un nodo | Lo deja no disponible o lo recupera |
| Tirar o recuperar región | Simula una caída regional completa |
| Clic en el nombre de una región | Permite elegir otra región o proveedor |
| Escribir / Leer | Lanza una sola operación desde la app |
| Tráfico: Auto / Manual | Envía operaciones de forma continua o solo cuando tú las lanzas |
| Pausar | Congela la animación |
| Reiniciar | Devuelve los nodos a la operación normal |
| Clic en el logo de la esquina | Permite elegir otro logo o subir el tuyo. Los que subes se guardan solo en tu navegador |

También puedes cambiar opciones como write concern y read preference para ver su efecto. El botón **Ayuda** resume los controles y el significado de cada color.

### Exportar a PDF

La página usa la impresión del navegador: presiona el botón y elige **Guardar como PDF** como destino. El documento sale en el idioma activo, con las regiones elegidas y, si seleccionaste uno, el logo del cliente.

| Documento | Dónde | Qué incluye |
| --- | --- | --- |
| Manual de operación de DR | Topologías de un solo clúster | Requisitos previos, failover, failback, ejercicio controlado, solución de problemas y registro del evento |
| Comparativa de DR | Pestaña **Comparativa** | Prioridades del negocio, puntaje orientativo, tabla completa, supuestos y fuentes |

El manual es un documento base: completa los datos en blanco y valídalo con un ejercicio antes de usarlo en una emergencia. Cubre un replica set sin sharding y no se genera para los 2 clústeres.

### Idioma

La página abre en español. Para cambiarla, usa los botones **EN**, **PT** y **ES**, o agrega el idioma a la URL: `index.html?lang=en`.

### Alcance

La simulación corre en cámara lenta, y sus datos y contadores son ilustrativos. Muchas latencias son estimadas o teóricas: mide los tiempos reales antes de tomar decisiones de arquitectura. El puntaje de la comparativa es orientativo y no reemplaza una validación técnica.

---

## English

An interactive page for learning how a MongoDB Atlas replica set works and comparing disaster recovery (DR) topologies. You can take down nodes or entire regions, see what happens to the application, and export the comparison and a DR operations manual as PDF.

Everything is simulated in the browser: it does not connect to any cluster.

### How to open it

1. Download `index.html` or clone the repository.
2. Open `index.html` in a modern browser.

There is nothing to install. The page is a single file and only needs internet access to open the documentation links.

### Suggested walkthrough

1. **Replica set:** review the theory and build a cluster with 3, 5 or 7 electable nodes across one, two or three Azure, AWS or GCP regions. Scenes include losing the primary, losing the majority, a rolling upgrade and online scaling.
2. **The four DR topologies:** choose a scenario and follow the numbered steps in each one.
   - 5 electable nodes in 3 regions (2+2+1)
   - 3 electable nodes in 2 regions (2+1), with the option to add 2 read-only (RO) nodes
   - 5 electable nodes in 2 regions (3+2), with the option to add 2 read-only (RO) nodes
   - 2 replicated clusters, with 3 electable nodes each
3. **Comparison:** select the business priorities, see which topology meets them best and save the result as a PDF.

### Controls

| Action | What it does |
| --- | --- |
| Scenario | **Real outage** takes down the primary region. **Controlled drill** moves production to DR with both regions available. **Isolated test** only applies to the 2 clusters |
| Read-only (RO) in DR | In the two-region options, adds 2 read-only nodes for comparison |
| Export procedure as PDF | Generates the DR operations manual for the topology on screen |
| Save as PDF | In the Comparison tab, saves the selected priorities and the full table |
| Click a node | Makes it unavailable or recovers it |
| Take down or recover a region | Simulates a full regional outage |
| Click a region name | Lets you choose another region or provider |
| Write / Read | Sends a single operation from the app |
| Traffic: Auto / Manual | Sends operations continuously, or only when you trigger them |
| Pause | Freezes the animation |
| Restart | Returns the nodes to normal operation |
| Click the logo in the corner | Lets you choose another logo or upload your own. Uploaded logos are saved only in your browser |

You can also change options such as write concern and read preference to see their effect. The **Help** button summarizes the controls and what each color means.

### Export to PDF

The page uses the browser's print function: press the button and choose **Save as PDF** as the destination. The document uses the current language, the selected regions and, if you chose one, the customer logo.

| Document | Where | What it includes |
| --- | --- | --- |
| DR operations manual | Single-cluster topologies | Prerequisites, failover, failback, controlled drill, troubleshooting and event log |
| DR comparison | **Comparison** tab | Business priorities, indicative score, full table, assumptions and sources |

The manual is a base document: fill in the blanks and validate it with a drill before using it in an emergency. It covers one replica set without sharding and is not generated for the 2 clusters.

### Language

The page opens in Spanish. To change it, use the **EN**, **PT** and **ES** buttons, or add the language to the URL: `index.html?lang=en`.

### Scope

The simulation runs in slow motion, and its data and counters are illustrative. Many latencies are estimated or theoretical: measure real times before making architecture decisions. The comparison score is indicative and does not replace a technical validation.

---

## Português

Página interativa para entender como funciona um replica set do MongoDB Atlas e comparar topologias de disaster recovery (DR). Você pode derrubar nós ou regiões inteiras, ver o que acontece com a aplicação e exportar em PDF o comparativo e um manual de operação de DR.

Tudo é uma simulação no navegador: a página não se conecta a nenhum cluster.

### Como abrir

1. Baixe o `index.html` ou clone o repositório.
2. Abra o `index.html` em um navegador moderno.

Não há nada para instalar. A página é um único arquivo e só precisa de internet para abrir os links da documentação.

### Roteiro sugerido

1. **Replica set:** revise a teoria e monte um cluster de 3, 5 ou 7 nós elegíveis em uma, duas ou três regiões do Azure, AWS ou GCP. Inclui cenas como a queda do primário, a perda da maioria, um rolling upgrade e a escalabilidade online.
2. **As quatro topologias de DR:** escolha um cenário e siga os passos numerados de cada uma.
   - 5 elegíveis em 3 regiões (2+2+1)
   - 3 elegíveis em 2 regiões (2+1), com a opção de somar 2 read-only (RO)
   - 5 elegíveis em 2 regiões (3+2), com a opção de somar 2 read-only (RO)
   - 2 clusters replicados, com 3 elegíveis em cada um
3. **Comparativo:** marque as prioridades do negócio, veja qual topologia as atende melhor e salve o resultado como PDF.

### Controles

| Ação | O que faz |
| --- | --- |
| Cenário | **Queda real** derruba a região primária. **Exercício controlado** move a produção para DR com as duas regiões disponíveis. **Teste isolado** só se aplica aos 2 clusters |
| Read-only (RO) em DR | Nas opções de duas regiões, adiciona 2 nós read-only para comparar |
| Exportar procedimento como PDF | Gera o manual de operação de DR da topologia na tela |
| Salvar como PDF | No Comparativo, salva as prioridades marcadas e a tabela completa |
| Clicar em um nó | Deixa o nó indisponível ou o recupera |
| Derrubar ou recuperar região | Simula uma queda regional completa |
| Clicar no nome de uma região | Permite escolher outra região ou provedor |
| Gravar / Ler | Envia uma única operação a partir da app |
| Tráfego: Auto / Manual | Envia operações de forma contínua ou só quando você as dispara |
| Pausar | Congela a animação |
| Reiniciar | Devolve os nós à operação normal |
| Clicar no logo do canto | Permite escolher outro logo ou enviar o seu. Os logos enviados ficam salvos apenas no seu navegador |

Você também pode alterar opções como write concern e read preference para ver o efeito. O botão **Ajuda** resume os controles e o significado de cada cor.

### Exportar para PDF

A página usa a impressão do navegador: pressione o botão e escolha **Salvar como PDF** como destino. O documento sai no idioma ativo, com as regiões escolhidas e, se você selecionou um, o logo do cliente.

| Documento | Onde | O que inclui |
| --- | --- | --- |
| Manual de operação de DR | Topologias de um único cluster | Pré-requisitos, failover, failback, exercício controlado, solução de problemas e registro do evento |
| Comparativo de DR | Aba **Comparativo** | Prioridades do negócio, pontuação orientativa, tabela completa, premissas e fontes |

O manual é um documento base: preencha os dados em branco e valide-o com um exercício antes de usá-lo em uma emergência. Ele cobre um replica set sem sharding e não é gerado para os 2 clusters.

### Idioma

A página abre em espanhol. Para mudar, use os botões **EN**, **PT** e **ES**, ou adicione o idioma à URL: `index.html?lang=pt`.

### Escopo

A simulação roda em câmera lenta, e seus dados e contadores são ilustrativos. Muitas latências são estimadas ou teóricas: meça os tempos reais antes de tomar decisões de arquitetura. A pontuação do comparativo é orientativa e não substitui uma validação técnica.
