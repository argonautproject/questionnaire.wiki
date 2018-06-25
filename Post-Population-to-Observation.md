Pre-pop/Post population simple cases

use query expression to Observation ( see [GG examples]() )

look at how can populate the components and relateds too...

|Questionnaire.item_use_case|Observation.code|Observation.value[x]|Observation.component.code|Observation.component.value[x]|hasMember.Observation(*"discriminator"*)|hasMember.Observation.code|hasMember.Observation.value[x]|hasMember.Observation.component.code|hasmember.Observation.component.value[x]|
|---|---|---|---|---|---|---|---|---|---|
|simplest case: 1 item, 1 code, 1 answer|code|answer||||||||
|multiple answers (i.e. choose all that apply): 1 item, 1 code, >1 answer|item.code|*{not used}*|item.code|answer||||||
|multiple repeats of same question (i.e. same set of questions for multiple family members)|code|*{not used}*|||e.g.,Observation.focus = family member|code|answer|||
|multiple repeats of same question with multiple answers|code|*{not used}*|||e.g.,Observation.focus = family member|code|*{not used}*|item.code|answer|