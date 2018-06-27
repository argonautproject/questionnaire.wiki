### Proposed extension to support inline scoring expressions 

scenario:  sum up all scores in a PHQ9 forn


~~~
"extension" : [{
   "url" : "http://hl7.org/fhir/StructureDefinition/variable",
   "valueExpression" : {
     "language" : "text/fhirpath", // or text or [your favorite lanquage here] or whatever
     "name" : "score",
     // when ordinal value is assumed to be on the answer
     // "expression" : "item.select(answer.value.
     //  extension("http://hl7.org/fhir/StructureDefinition/valueset-ordinalValue").value.
     //     aggregate($this + $total, 0)"
     // contained questionnaire
     // "expression" : "item.select(answer.value as Coding).aggregate(
     //  questionnaire.resolve().contained.where(id = "PHQ-9").compose.include.concept.where(code=$this)
     //     .extension("http://hl7.org/fhir/StructureDefinition/valueset-ordinalValue").value + $total, 0)"
     //
     // terminology server, if ordinal value is in the tx
     // "expression" : "item.select(answer.value as Coding).aggregate(
     //  txServer.lookup($this.system, $this.code).property.where(code='ordinal').value + $total, 0)"  
     "expression" : "answers().sum(value.ordinal())"
~~~


or


~~~    
   }

   "extension" : [{
     "url" : "http://hl7.org/fhir/StructureDefinition/variable",
     "extension": [{
       "url" : "name",
       "valueString" : "score"
     },
     {
       "url" : "expression",
       "valueExpression" : {
         "language" : "text/fhirpath",
         "expression" : "answers().sum(value.ordinal())"
     }
  }

So the "Expression" data type is based on the elements in TriggerDefinition, and the "variable"
 extension is a complex that has a "name" and an "expression". Thoughts?

~~~

Conclusion for Argonaut Q:
- These proposed extensions are based on blue sky dataType 'Expression' and will need to wait for R5
- Our scoring solution is still a text based instruction in a hidden display item. (see the [PHQ9 example](https://argonautproject.github.io/questionnaire/Questionnaire-questionnaire-example-phq9.html))

