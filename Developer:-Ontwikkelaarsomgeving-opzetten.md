## Je omgeving opzetten

## Tips & tricks

Verder delen we graag nog enkele tips & tricks die handig kunnen zijn tijdens de ontwikkeling van Dwengo-1 maar ook bij andere projecten.

**`git pull --rebase=interactive` voor linting changes**

Als je lokaal nog nieuwe commits hebt gemaakt, maar je bent vergeten de upstream changes te pullen, meestal doordat de Actions linting en formatting hebben goed gezet, kan je de changes alsnog binnenhalen, zonder dat je daarvoor de upstream branch moet mergen, met het command

```sh
git pull --rebase=interactive
```