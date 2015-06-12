**Krótki opis implementacji**

* W naszej platformie zostały stworzone 3 rodzaje agentów komunikujących się ze sobą:

    - **Human Tissue Agent** - agent znajdujący się w tkance, gromadzący zadane informacje.
    - **Bloodstream Agent** - agent przemieszczający się po układzie krwionośnym, zbiera informacje od agentów tkankowych
    - **Data Summary Agent** - "duży" agent, odpowiedzialny za zbieranie i podsumowywanie danych otrzymanych od agentów z układu krwionośnego.

* Dane są przekazywane między agentami za pomocą specjalnie do tego przeznaczonych buforów na dane:

![](https://github.com/Kelleth/age3-nanorobots/blob/dummy-agents-parallel/human-body-agent-platform/src/main/resources/pl/edu/agh/toik/human/body/toik.png)

* Rozmieszczeniem buforów oraz poźniejszym informowaniem agenów z krwioobiegu o ich położeniu zajmuje się platforma
* dane gromadzone przez agentów z tkanek są umieszczane w licznych buforach, skąd są następnie pobierane przez agentów z krwioobiegu.
* dane pozyskane przez agentów z krwioobiegu są przekazywane do jednego zbiorczego bufora na dane, z którego z kolei dane odczytuje agent odpowiedzialny za agregowanie danych od agentów z kwioobiegu
* położenie agentów, buforów oraz trasa po której poruszają się agenci z krwioobiegu - wszystko to jest usytuowane na osi [0, y], gdzie jedynie współrzędna y się zmienia.

**Konfiguracja platformy**

Poniżej widzimy przykładową konfigurację platformy, gdzie liczba agentów w krwioobiegu wynosi 1000000, zaś liczba agentów w tkankach ludzkich jest równa 1000

```
configuration {

		agent {
			agentClass = pl.edu.agh.toik.human.body.DataSummaryAgent
		}

		repeat(1000000) { index ->
			agent {
				agentClass = pl.edu.agh.toik.human.body.BloodstreamAgent
			}
		}

		repeat(1000) { index ->
			agent {
				agentClass = pl.edu.agh.toik.human.body.HumanTissueAgent
			}
		}
}
```
`