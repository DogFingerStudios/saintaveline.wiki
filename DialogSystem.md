## Introduction

When initiating interaction one of these things will happen:

1. The player is given a choice of things to say to the npc
2. The player has no option and thus just starts speaking to the npc
3. The npc says something to player

Conversations can end in one of these ways:

1. The player aborts the conversation (i.e. by walking away, pressing escape, etc)
2. The npc ends the conversation (i.e. by saying something like "I have to go now, see you later!")
3. The player ends the conversation (i.e. by saying something like "I have to go now, see you later!")


```mermaid
  graph TD;
    PreIntro[*Player initiates conversation*]-->Intro;
    Intro[**FlavaPop**: Move along, sir! Curfew begins in 10 minutes!]-->A[Respond Respectfully];
    Intro-->B[Respond Disrespectfully];
    Intro-->C[Ignore];
    A-->Intro;
    B-->D[FlavaPop: What did you say to me?];
    D-->E[Respond Respectfully];
    E-->Intro;
    D-->F[Respond Disrespectfully];
    F-->G[*FlavaPop attacks*];
```


```
[ ] Respond Respectfully
[ ] Respond Disrespectfully
[ ] Ignore
```

This conversation tree takes place when the Player has arrived home and is inside the building. The player can converse with the guards outside the building.
```mermaid
  graph TD;
    PreIntro[*]-->Intro;
    Intro[**Guard** <br/> Stay inside!];
    Intro-->C1{...};
    C1-->|Respond Respectfully| A[**Player**<br/>'Yes sir! Please forgive me!'];
    C1-->| Respond Disrespectfully| B[fa:fa-thumbs-down 'Get out of my sight before I bash your head in!'];
    C1-->|Ignore| C[fa:fa-hand No change];

```

---

```mermaid
  graph TD;
    PreIntro[*]-->Intro;
    Intro[**Guard** <br/> Stay inside!];
 
    Intro-->|Respond Respectfully| A[**Player**<br/>'Yes sir! Please forgive me!'];    
    A-->A1(_Create `RelationshipTraits` object and increase `Love`_);
    A1-->Exit[Exit conversation];


    Intro-->| Respond Disrespectfully| B[fa:fa-thumbs-down 'Get out of my sight before I bash your head in!'];
    Intro-->|Ignore| C[fa:fa-hand No change];
    C-->Exit;

```

Dialog
  - CharacterName: FlavaPop
  - Text: Move along, sir! Curfew begins in 10 minutes!
  - Audio: [reference]
  