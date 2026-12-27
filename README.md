# MongoDB Atlas: Replica Set and DR Visualizer

[Español](#español) · [English](#english) · [Português](#português)

---

## Español

Página interactiva para entender cómo funciona un replica set de MongoDB Atlas y comparar topologías de disaster recovery (DR). Puedes tirar nodos o regiones completas y ver qué pasa con la aplicación.

Todo es una simulación en el navegador: no se conecta a ningún clúster.

### Cómo abrirla

1. Descarga `index.html` o clona el repositorio.
2. Abre `index.html` en un navegador moderno.

No hay nada que instalar. La página está en un solo archivo y solo necesita internet para abrir los enlaces a la documentación.

### Recorrido sugerido

1. **Replica set:** repasa la teoría y arma un clúster de 3, 5 o 7 nodos electables en una, dos o tres regiones de Azure, AWS o GCP. Incluye escenas como la caída del primario, la pérdida de mayoría, un rolling upgrade y el escalado en línea.
2. **Las tres topologías de DR:** sigue los pasos numerados de cada una.
   - 5 nodos en 3 regiones
   - 5 nodos + 1 read-only en 2 regiones
   - 2 clústeres replicados
3. **Comparativa:** marca las prioridades del negocio y revisa qué topología las cumple mejor.

### Controles

| Acción | Qué hace |
| --- | --- |
| Clic en un nodo | Lo deja no disponible o lo recupera |
| Tirar o recuperar región | Simula una caída regional completa |
| Clic en el nombre de una región | Permite elegir otra región o proveedor |
| Escribir / Leer | Lanza una sola operación desde la app |
| Tráfico: Auto / Manual | Envía operaciones de forma continua o solo cuando tú las lanzas |
| Pausar | Congela la animación |
| Reiniciar | Devuelve los nodos a la operación normal |
| Clic en el logo de la esquina | Permite elegir otro logo o subir el tuyo. Los que subes se guardan solo en tu navegador |

También puedes cambiar opciones como write concern y read preference para ver su efecto. El botón **Ayuda** resume los controles y el significado de cada color.

### Idioma

La página abre en español. Para cambiarla, usa los botones **EN**, **PT** y **ES**, o agrega el idioma a la URL: `index.html?lang=en`.

### Alcance

La simulación corre en cámara lenta, y sus datos y contadores son ilustrativos. Muchas latencias son estimadas o teóricas: mide los tiempos reales antes de tomar decisiones de arquitectura.

---

## English

An interactive page for learning how a MongoDB Atlas replica set works and comparing disaster recovery (DR) topologies. You can take down nodes or entire regions and see what happens to the application.

Everything is simulated in the browser: it does not connect to any cluster.

### How to open it

1. Download `index.html` or clone the repository.
2. Open `index.html` in a modern browser.

There is nothing to install. The page is a single file and only needs internet access to open the documentation links.

### Suggested walkthrough

1. **Replica set:** review the theory and build a cluster with 3, 5 or 7 electable nodes across one, two or three Azure, AWS or GCP regions. Scenes include losing the primary, losing the majority, a rolling upgrade and online scaling.
2. **The three DR topologies:** follow the numbered steps in each one.
   - 5 nodes in 3 regions
   - 5 nodes + 1 read-only in 2 regions
   - 2 replicated clusters
3. **Comparison:** select the business priorities and see which topology meets them best.

### Controls

| Action | What it does |
| --- | --- |
| Click a node | Makes it unavailable or recovers it |
| Take down or recover a region | Simulates a full regional outage |
| Click a region name | Lets you choose another region or provider |
| Write / Read | Sends a single operation from the app |
| Traffic: Auto / Manual | Sends operations continuously, or only when you trigger them |
| Pause | Freezes the animation |
| Restart | Returns the nodes to normal operation |
| Click the logo in the corner | Lets you choose another logo or upload your own. Uploaded logos are saved only in your browser |

You can also change options such as write concern and read preference to see their effect. The **Help** button summarizes the controls and what each color means.

### Language

The page opens in Spanish. To change it, use the **EN**, **PT** and **ES** buttons, or add the language to the URL: `index.html?lang=en`.

### Scope

The simulation runs in slow motion, and its data and counters are illustrative. Many latencies are estimated or theoretical: measure real times before making architecture decisions.

---

## Português

Página interativa para entender como funciona um replica set do MongoDB Atlas e comparar topologias de disaster recovery (DR). Você pode derrubar nós ou regiões inteiras e ver o que acontece com a aplicação.

Tudo é uma simulação no navegador: a página não se conecta a nenhum cluster.

### Como abrir

1. Baixe o `index.html` ou clone o repositório.
2. Abra o `index.html` em um navegador moderno.

Não há nada para instalar. A página é um único arquivo e só precisa de internet para abrir os links da documentação.

### Roteiro sugerido

1. **Replica set:** revise a teoria e monte um cluster de 3, 5 ou 7 nós elegíveis em uma, duas ou três regiões do Azure, AWS ou GCP. Inclui cenas como a queda do primário, a perda da maioria, um rolling upgrade e a escalabilidade online.
2. **As três topologias de DR:** siga os passos numerados de cada uma.
   - 5 nós em 3 regiões
   - 5 nós + 1 read-only em 2 regiões
   - 2 clusters replicados
3. **Comparativo:** marque as prioridades do negócio e veja qual topologia as atende melhor.

### Controles

| Ação | O que faz |
| --- | --- |
| Clicar em um nó | Deixa o nó indisponível ou o recupera |
| Derrubar ou recuperar região | Simula uma queda regional completa |
| Clicar no nome de uma região | Permite escolher outra região ou provedor |
| Gravar / Ler | Envia uma única operação a partir da app |
| Tráfego: Auto / Manual | Envia operações de forma contínua ou só quando você as dispara |
| Pausar | Congela a animação |
| Reiniciar | Devolve os nós à operação normal |
| Clicar no logo do canto | Permite escolher outro logo ou enviar o seu. Os logos enviados ficam salvos apenas no seu navegador |

Você também pode alterar opções como write concern e read preference para ver o efeito. O botão **Ajuda** resume os controles e o significado de cada cor.

### Idioma

A página abre em espanhol. Para mudar, use os botões **EN**, **PT** e **ES**, ou adicione o idioma à URL: `index.html?lang=pt`.

### Escopo

A simulação roda em câmera lenta, e seus dados e contadores são ilustrativos. Muitas latências são estimadas ou teóricas: meça os tempos reais antes de tomar decisões de arquitetura.
