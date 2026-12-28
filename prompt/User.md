Example 1
Input:
(b) Electronic records. Persons who use electronic systems to create, modify, maintain, archive, retrieve, or transmit records required under this chapter must ensure that the systems used are capable of generating accurate and complete copies of records in both human readable and electronic form suitable for inspection, review, and copying by the Food and Drug Administration. Persons shall implement procedures to protect records to enable their accurate and ready retrieval throughout the records retention period.
Output:
{"obligations": [
{"Actor": "Persons who use electronic systems to create, modify, maintain, archive, retrieve, or transmit records required under this chapter", "Action": "ensure", "Object": "that the systems used are capable of generating accurate and complete copies of records in both human readable and electronic form", "Condition": "suitable for inspection, review, and copying by the Food and Drug Administration"},
{"Actor": "Persons", "Action": "implement", "Object": "procedures to protect records", "Condition": "to enable their accurate and ready retrieval throughout the records retention period"}
]}

Example 2
Input:
(c) Submission of information. Any person submitting information to the Food and Drug Administration shall ensure that the submission is truthful and not misleading in any particular. The submitter must retain records supporting the submission and must make such records available to the agency upon request.
Output:
{"obligations": [
{"Actor": "Any person submitting information to the Food and Drug Administration", "Action": "ensure", "Object": "that the submission is truthful and not misleading in any particular", "Condition": "None"},
{"Actor": "The submitter", "Action": "retain", "Object": "records supporting the submission", "Condition": "None"},
{"Actor": "The submitter", "Action": "make ... available", "Object": "such records ... to the agency", "Condition": "upon request"}
]}

Example 3
Input:
(d) Inspection and access to records. Persons subject to this chapter shall permit authorized employees of the Food and Drug Administration, at reasonable times and in a reasonable manner, to have access to and copy records required to be maintained under this chapter. Such persons must provide reasonable assistance to facilitate the inspection of such records.
Output:
{"obligations": [
{"Actor": "Persons subject to this chapter", "Action": "permit", "Object": "authorized employees of the Food and Drug Administration ... to have access to and copy records required to be maintained under this chapter", "Condition": "at reasonable times and in a reasonable manner"},
{"Actor": "Such persons", "Action": "provide", "Object": "reasonable assistance to facilitate the inspection of such records", "Condition": "None"}
]}

Now extract obligations from this input. Do not extract anything from the examples.

<CONTEXT>
{{context}}
</CONTEXT>

<TARGET_TEXT>
{{text}}
</TARGET_TEXT>
