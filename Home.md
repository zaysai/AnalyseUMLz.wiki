Welcome to the AnalyseUMLz wiki!

---

## Productbeschrijving

De Evenementenplanner voor Groepen is een webapplicatie gericht op studenten, waarmee zij eenvoudig groepsactiviteiten kunnen plannen. De applicatie biedt extra functionaliteiten zoals budgetbeheer, stemmingen voor data en locaties, en een geïntegreerde chatfunctie.

---

## User Story Mapping

### 1. Evenement aanmaken
- **Gebruiker kan een nieuw evenement aanmaken.**
- **Gebruiker kan titel, beschrijving en categorie toevoegen.**
- **Gebruiker kan een datum of poll voor een datum instellen.**
- **Gebruiker kan een locatie of poll voor locaties instellen.**
- **Gebruiker kan andere gebruikers uitnodigen.**

---

## Personas

### Persona 1: Zayd de Organisator
- **Leeftijd**: 21 jaar  
- **Studie**: Communicatiewetenschappen  
- **Beschrijving**: Zayd organiseert vaak groepsactiviteiten en wil een makkelijke manier om taken te verdelen en de beschikbaarheid van vrienden te checken.  
- **Problemen**: Huidige planning via WhatsApp en Excel is tijdrovend en onoverzichtelijk.  
- **Doelen**: Een centrale plek voor planning en communicatie.

### Persona 2: Tom de Deelnemer
- **Leeftijd**: 20 jaar  
- **Studie**: Informatica  
- **Beschrijving**: Tom wil gewoon op de hoogte blijven van evenementen en snel kunnen stemmen op datums en locaties.  
- **Problemen**: Te veel berichten in groepschats, verwarring over de definitieve plannen.  
- **Doelen**: Eenvoudige manier om updates te ontvangen en te stemmen.

### Persona 3: Tim de Budgetbeheerder
- **Leeftijd**: 21 jaar  
- **Studie**: Bedrijfskunde  
- **Beschrijving**: Tim houdt graag het overzicht over de kosten en wil een eerlijke verdeling binnen de groep.  
- **Problemen**: Moeilijk om betalingen bij te houden en ervoor te zorgen dat iedereen eerlijk bijdraagt.  
- **Doelen**: Een gedeeld budgetbeheer binnen de app.

---

## Conceptueel Model

### Belangrijke Entiteiten:
- **Gebruiker**: Heeft een profiel en kan evenementen beheren.
- **Evenement**: Heeft een datum, locatie en deelnemers.
- **Stemronde**: Optie voor het kiezen van data en locaties.
- **Chat**: Groepsgesprek per evenement.
- **Budget**: Overzicht van de uitgaven en bijdragen van deelnemers.

---

## Functionele Analyse

### Belangrijke Functionaliteiten:
- Evenement aanmaken en beheren
- Deelnemers uitnodigen
- Stemmen op datum en locatie
- Budgetbeheer met kostenverdeling
- Chatfunctie voor communicatie
- Notificaties voor updates

---

## Wireframes (beschrijving)

### Dashboard
- Overzicht van evenementen.

### Evenement Detailpagina
- Informatie over datum, locatie, deelnemers.

### Stemfunctie
- Lijst met beschikbare opties.

### Budgetbeheer
- Overzicht van kosten en betalingen.

### Chatfunctie
- Berichtenuitwisseling binnen een evenement.

---

## Use Case Diagram

Dit diagram beschrijft hoe gebruikers omgaan met de belangrijkste functies van de app. Het visualiseert interacties zoals het aanmaken van evenementen, uitnodigen van deelnemers, stemmen, en beheren van het budget.

from graphviz import Digraph

# Create a new directed graph
dot = Digraph('Use Case Diagram', format='png')

# Define actors
dot.node('O', 'Organisator', shape='actor')
dot.node('D', 'Deelnemer', shape='actor')
dot.node('S', 'Systeem', shape='actor')

# Define use cases
dot.node('UC1', 'Evenement aanmaken', shape='ellipse')
dot.node('UC2', 'Deelnemers uitnodigen', shape='ellipse')
dot.node('UC3', 'Stemronde starten', shape='ellipse')
dot.node('UC4', 'Stemmen op datum/locatie', shape='ellipse')
dot.node('UC5', 'Chatten over evenement', shape='ellipse')
dot.node('UC6', 'Budget beheren', shape='ellipse')
dot.node('UC7', 'Notificaties versturen', shape='ellipse')

# Connect actors to use cases
dot.edge('O', 'UC1')
dot.edge('O', 'UC2')
dot.edge('O', 'UC3')
dot.edge('O', 'UC6')

dot.edge('D', 'UC4')
dot.edge('D', 'UC5')

dot.edge('S', 'UC7')
dot.edge('UC3', 'UC4', label='<<include>>')
dot.edge('UC2', 'UC5', label='<<include>>')

# Render the diagram
diagram_path = "/mnt/data/use_case_diagram.png"
dot.render(diagram_path, format="png", cleanup=False)

# Return the file path
diagram_path

---

## Activiteitendiagram

Dit diagram visualiseert de stappen van het plannen en organiseren van een evenement, van het aanmaken tot het einde van het evenement.

---

## Klassendiagram

Dit diagram laat de structuur van de belangrijkste klassen en hun relaties zien, zoals de **Evenement**, **Gebruiker**, **Chat**, en **Budget** klassen, en hoe ze met elkaar communiceren.

---