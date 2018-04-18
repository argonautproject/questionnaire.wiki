|R3|R3 Mapping to R4|R4|R2 Mapping to R4
|---|---|---|---|
|Questionnaire|Questionnaire|Questionnaire|Questionnaire
|Questionnaire.url|Questionnaire.url|Questionnaire.url|New Element in R3
|Questionnaire.identifier|Questionnaire.identifier|Questionnaire.identifier|Questionnaire.identifier
|Questionnaire.version|Questionnaire.version|Questionnaire.version|Questionnaire.version
|Questionnaire.name|Questionnaire.name|Questionnaire.name|New Element in R3
|Questionnaire.title|Questionnaire.title|Questionnaire.title|New Element in R3
|blank1|New Element in R4|Questionnaire.derivedFrom|New Element in R4
|Questionnaire.status|Questionnaire.status|Questionnaire.status|Questionnaire.status
|Questionnaire.experimental|Questionnaire.experimental|Questionnaire.experimental|New Element in R3
|Questionnaire.subjectType|Questionnaire.subjectType|Questionnaire.subjectType|Questionnaire.subjectType
|Questionnaire.date|Questionnaire.date|Questionnaire.date|Questionnaire.date
|Questionnaire.publisher|Questionnaire.publisher|Questionnaire.publisher|Questionnaire.publisher
|Questionnaire.contact|Questionnaire.contact|Questionnaire.contact|Questionnaire.telecom
|Questionnaire.description|Questionnaire.description|Questionnaire.description|New Element in R3
|Questionnaire.useContext|Questionnaire.useContext|Questionnaire.useContext|New Element in R3
|Questionnaire.jurisdiction|Questionnaire.jurisdiction|Questionnaire.jurisdiction|New Element in R3
|Questionnaire.purpose|Questionnaire.purpose|Questionnaire.purpose|New Element in R3
|Questionnaire.copyright|Questionnaire.copyright|Questionnaire.copyright|New Element in R3
|Questionnaire.approvalDate|Questionnaire.approvalDate|Questionnaire.approvalDate|New Element in R3
|Questionnaire.lastReviewDate|Questionnaire.lastReviewDate|Questionnaire.lastReviewDate|New Element in R3
|Questionnaire.effectivePeriod|Questionnaire.effectivePeriod|Questionnaire.effectivePeriod|New Element in R3
|Questionnaire.code|Questionnaire.code|Questionnaire.code|New Element in R3
|Questionnaire.item|Questionnaire.item|Questionnaire.item|Questionnaire.group
|Questionnaire.item.linkId|Questionnaire.item.linkId|Questionnaire.item.linkId|"Questionnaire.group.linkId| Questionnaire.group.question.linkId"
|Questionnaire.item.definition|Questionnaire.item.definition|Questionnaire.item.definition|New Element in R3
|Questionnaire.item.code|Questionnaire.item.code|Questionnaire.item.code|"Questionnaire.group.concept| Questionnaire.group.question.concept"
|Questionnaire.item.prefix|Questionnaire.item.prefix|Questionnaire.item.prefix|Questionnaire.group.title ??
|Questionnaire.item.text|Questionnaire.item.text|Questionnaire.item.text|"Questionnaire.group.text| Questionnaire.group.question.text"
|Questionnaire.item.type|Questionnaire.item.type|Questionnaire.item.type|Questionnaire.group.question.type
|Questionnaire.item.enableWhen|Questionnaire.item.enableWhen|Questionnaire.item.enableWhen|New Element in R3
|Questionnaire.item.enableWhen.question|Questionnaire.item.enableWhen.question|Questionnaire.item.enableWhen.question|New Element in R3
|Questionnaire.item.enableWhen.hasAnswer|Questionnaire.item.enableWhen.hasAnswer (0..1 type boolean)|Questionnaire.item.enableWhen.operator|New Element in R3
|Questionnaire.item.enableWhen.answer[x]|Questionnaire.item.enableWhen.answer[x] (0..1)|Questionnaire.item.enableWhen.answer[x]|New Element in R3
|blank2|New Element in R4|Questionnaire.item.enableBehavior|New Element in R4
|Questionnaire.item.required|Questionnaire.item.required|Questionnaire.item.required|"Questionnaire.group.required| Questionnaire.group.question.required"
|Questionnaire.item.repeats|Questionnaire.item.repeats|Questionnaire.item.repeats|"Questionnaire.group.repeats|Questionnaire.group.question.repeats"
|Questionnaire.item.readOnly|Questionnaire.item.readOnly|Questionnaire.item.readOnly|New Element in R3
|Questionnaire.item.maxLength|Questionnaire.item.maxLength|Questionnaire.item.maxLength|New Element in R3
|Questionnaire.item.options|Questionnaire.item.options  (type Reference(ValueSet))|Questionnaire.item.options|Questionnaire.group.question.options
|Questionnaire.item.option|Questionnaire.item.option|Questionnaire.item.option|Questionnaire.group.question.option
|Questionnaire.item.option.value[x]|Questionnaire.item.option.value[x]|Questionnaire.item.option.value[x]|New Element in R3
|blank3|New Element in R4|Questionnaire.item.option.initialSelected|New Element in R4
|blank4|New Element in R4|Questionnaire.item.initial|New Element in R4
|Questionnaire.item.initial[x]|Questionnaire.item.initial[x] |Questionnaire.item.initial.value[x]|New Element in R3
|Questionnaire.item.item|Questionnaire.item.item|Questionnaire.item.item|"Questionnaire.group.group| Questionnaire.group.question.group"