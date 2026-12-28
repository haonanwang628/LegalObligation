Task:
Extract all **obligatory regulatory requirements** from the following regulatory text.

Definition of an obligatory regulation:
A sentence that imposes a **mandatory duty, responsibility, or required action** on an actor.

Obligations often contain language such as:
- must
- shall
- required to
- responsible for
- must ensure
- must include
- must maintain
- must implement
- is responsible for
- is required
- must be
- must contain

However, the wording may vary. Extract any statement that clearly imposes a **mandatory regulatory requirement**.

Instructions:
1. Identify sentences that impose mandatory obligations.
2. Do NOT infer obligations that are not stated.
3. Ignore recommendations such as "may", "should", or "recommend".
4. Split compound obligations into separate entries when possible.
5. For each obligation extract:
   - Actor
   - Action (main verb)
   - Object (what the action applies to)
   - Condition (if applicable)
6. If no condition exists, write "None".

Output format:
Numbered list using these labels exactly:
Actor:
Action:
Object:
Condition:

Few-shot examples:
Example 1
Input:
"(b) Electronic records. 
Persons who use electronic systems to create, modify, maintain, archive, retrieve, or transmit records required under this chapter must ensure that the systems used are capable of generating accurate and complete copies of records in both human readable and electronic form suitable for inspection, review, and copying by the Food and Drug Administration. Persons shall implement procedures to protect records to enable their accurate and ready retrieval throughout the records retention period."

Expected output:
1. Actor: Persons who use electronic systems to create, modify, maintain, archive, retrieve, or transmit records
   Action: Ensure
   Object: systems used are capable of generating accurate and complete copies of records
   Condition: suitable for inspection, review, and copying by the Food and Drug Administration

2. Actor: Persons
   Action: Implement
   Object: procedures to protect records
   Condition: to enable accurate and ready retrieval throughout the records retention period


Example 2
Input:
"(c) Submission of information. 
Any person submitting information to the Food and Drug Administration shall ensure that the submission is truthful and not misleading in any particular. 
The submitter must retain records supporting the submission and must make such records available to the agency upon request."

Expected output:
1. Actor: Any person submitting information to the Food and Drug Administration
   Action: Ensure
   Object: submission is truthful and not misleading
   Condition: None

2. Actor: The submitter
   Action: Retain
   Object: records supporting the submission
   Condition: None

3. Actor: The submitter
   Action: Make available
   Object: records supporting the submission to the agency
   Condition: upon request


Example 3
Input:
"(d) Inspection and access to records. 
Persons subject to this chapter shall permit authorized employees of the Food and Drug Administration, at reasonable times and in a reasonable manner, to have access to and copy records required to be maintained under this chapter. Such persons must provide reasonable assistance to facilitate the inspection of such records."

Expected output:
1. Actor: Persons subject to this chapter
   Action: Permit
   Object: authorized employees of the Food and Drug Administration to access and copy records required to be maintained
   Condition: at reasonable times and in a reasonable manner

2. Actor: Such persons
   Action: Provide
   Object: reasonable assistance to facilitate inspection of records
   Condition: None

Now extract obligations from this input.

Input:
{excerpt}

Expected output:
