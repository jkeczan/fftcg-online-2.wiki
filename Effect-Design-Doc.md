# This document is intended to provide the overall design for the card effect mechanic. The current goal is to provide a complete system that allows cards to be scripted quickly and easily as new cards come out. The plan is to create these scripts in JSON and associate them to the open FFTCG Data Repo here [FFTCG Data](https://github.com/jeff-bacon/fftcg-data). Additionally, the engine should provide a mechanism to allow cards to be custom scripted via code for complex use cases.

The following concept is proposed: (need to dig up my notes here)

The rule system should follow a "component" model where every entry in the script translate to an object in the codebase. An example in code would be:

![image](https://github.com/jkeczan/fftcg-online-2/assets/193130/8b4b8395-2bc4-45c6-8356-8086b57d1734)

```typescript
// CardFactory returns all metadata about the card.
const zidane = CardFactory.newCard(serial)

zidane.addEffect(
    new Effect('')
       .trigger(new Trigger('ON_ATT'))
       .change(new HandRevealEffect())

zidane.addEffect(
   newEffect('')
      .trigger('ON_DISCARD')
      .change(new CPChangeEvent())

zidane.addEffect(
    newEffect('')
      .trigger('FIELD')
      .change()
    
)

```