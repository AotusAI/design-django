---
name: Django design rules
description: Django design edit rules. Use when editing Django source from Design Mode or for design changes in that stack.
trigger: manual
---
# Django: Design Mode edit rules

Django templates. Keep {% %} tags, {{ }} variables and filters intact; change classes in the markup. Text goes through {% translate %} / {% blocktranslate %} when the template already does (edit locale/ .po files). Static files through {% static %}.
