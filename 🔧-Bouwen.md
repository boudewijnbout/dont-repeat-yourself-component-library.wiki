Het bouwen van de CMD Midterm website met componenten uit de component library was niet ontzettend moeilijk. Ik begon met bouwen door de code van vorige sprint over te nemen voor deze opdracht en vervolgens de component library te downloaden vanuit NPM, zodat ik deze kon importeren en gebruiken. Vervolgens kon ik op mijn homepagina in SvelteKit mijn component aanroepen en dit werkte eigenlijk direct goed. 

Zie hieronder nog een aantal code voorbeelden die ik heb geschreven om de component library te gebruiken:

### Component importeren

```js
import {StandardSection} from "cmd-midterm-components";
```

### Component gebruiken

```js
<StandardSection sections={[
		{
			title: '1.0 Beoogde leerresultaten',
			links: [
				{ text: 'Humanity-centered digital designers', href: '/' },
				{ text: 'Competenties', href: '/' },
				{ text: 'Werkveld en maatschappij', href: '/' },
				{ text: 'Ontwikkelingen', href: '/' },
				{ text: `Ambities en dillema's`, href: '/' }
			]
		},
		{
			title: '2.0  Onderwijsleeromgeving',
			links: [
				{ text: 'Onderwijsvisie en didactiek', href: '/' },
				{ text: 'Curriculumopbouw', href: '/' },
				{ text: 'Borging onderwijskwaliteit', href: '/' },
				{ text: 'Onderwijs en praktijk', href: '/' },
				{ text: 'Onderwijs en onderzoek', href: '/' },
				{ text: 'Internationalisering', href: '/' },
				{ text: 'Studenten begeleiding', href: '/' },
				{ text: 'Digitale en analoge voorzieningen', href: '/' },
				{ text: `Ambities en dillema's`, href: '/' }
			]
		},
		{
			title: '3.0  Toetsing',
			links: [
				{ text: 'Toetsbeleid en -plan', href: '/' },
				{ text: 'Toetsprogramma en -praktijk', href: '/' },
				{ text: 'Toetsing en feedback', href: '/' },
				{ text: 'Borging en kwaliteit', href: '/' },
				{ text: `Ambities en dillema's`, href: '/' }
			]
		},
		{
			title: '4.0  Gerealiseerde leerresultaten',
			links: [
				{ text: 'Afstudeerproces', href: '/' },
				{ text: 'Borging afstudeerniveau vanuit examencommissie', href: '/' },
				{ text: `Ambities en dillema's`, href: '/' }
			]
		}
	]} />
```