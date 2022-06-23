Dit is de week waarin ik moet knallen. Ik heb erg veel over UX en design nagedacht de afgelopen tijd maar eigenlijk nog niet zoveel code geschreven. Ik ben vorige week pas begonnen met het implementeren van Clientside JS en alleen voor het formulier.
<details>
  <summary>code script.js</summary>

```js
// adds class to element
function addClass(element, className) {
    element.classList.add(className);
};

//removes class from element
function deleteClass(element, className) {
    element.classList.remove(className);
}


function showSubmitBtn() {
    if (i >= fieldset.length) {
        submitBtn.classList.remove('hide');
        nextBtn.classList.add('hide');
    }
}

function updateFormSteps() {
    document.querySelector(`fieldset:nth-of-type(${i})`).classList.add('hide');
    document.querySelector(`fieldset:nth-of-type(${i})`).classList.remove('show');
    i++;
    console.log('i =', i);
    document.querySelector(`fieldset:nth-of-type(${i})`).classList.add('show');

    showSubmitBtn();

}
// FORM
// when JS is enabled
if (form) {
    addClass(submitBtn, 'hide');
    addClass(fieldset[1], 'hide');
    addClass(fieldset[2], 'hide');
    addClass(fieldset[3], 'hide');
    addClass(fieldset[4], 'hide');
    addClass(fieldset[5], 'hide');
    deleteClass(nextBtn, 'hide');

    nextButtons.forEach(e => e.addEventListener('click', () => {
        updateFormSteps()
        updateProgressBar()

    }));

    function updateProgressBar() {
        const totalFieldsets = fieldset.length;
        const width = i / totalFieldsets
        formProgress.style.width = width * 100 + '%';

    }
}
// END FORM
```
</details>

Ik ben aan de slag gegaan met het zoeken op internet hoe ik het beste progress bars kan maken. Helaas is het mij nog niet gelukt om deze te kunnen updaten. Voor nu zijn ze nog geanimeerd met CSS en dus geen echte indicatie.

### Feedback met Winnie & Wouter

### Code & Design reviews

### Wat ga ik allemaal doen voor volgende week?

