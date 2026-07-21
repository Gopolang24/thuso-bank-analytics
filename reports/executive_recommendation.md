# Executive Recommendation: Segmentation & Default-Risk Integration

**Recommendation**

Hierarchical Clustering and K-Means should both be retained, in the
combination established in the Part A comparison: K-Means deployed for
routine campaign targeting, with Hierarchical Clustering re-run
periodically to detect outlier customers K-Means structurally cannot
flag. That recommendation was grounded in near-parity between the two
methods\' segmentations and Hierarchical Clustering\'s unique
outlier-detection capability. The Part B integration reinforces it for a
further reason: neither method\'s segments differentiate default risk in
any meaningful way, within-segment variation in predicted default
probability is 36 to 55 times larger than variation between segment
averages. Since neither approach offers a risk-differentiation advantage
over the other, there is no basis to prefer one method\'s segments over
the other\'s for risk-based purposes, and the original combination
recommendation, one method for operational deployment, one for periodic
diagnostic value, stands unchanged.

**Using Segments and Risk Predictions Together**

The segment-risk analysis confirms segment membership carries almost no
risk information: as established above, within-segment variation in
predicted default probability is 36 to 55 times larger than variation
between segment averages. Segments should not be used to differentiate
risk-based treatment. A campaign assuming \"Segment X is riskier than
Segment Y\" would be acting on a signal the data does not support.

Instead, the bank should treat channel-based segmentation and
default-risk scoring as two independent decision axes, since the two
carry no shared information. Segment membership should continue to drive
how a customer is reached, for example, app-primary customers receiving
in-app offers, branch-primary customers receiving in-branch
communication. The risk score should independently drive whether a
customer receives proactive outreach: a high-risk customer should be
contacted proactively regardless of which segment they belong to, while
routine campaign messaging continues to vary by segment for engagement
reasons unrelated to risk.

**Two South African-Context Risks and Mitigations**

Proxy discrimination via channel. Both segmentations are defined almost
entirely by primary banking channel, not customer behaviour. Channel
choice is not itself a protected characteristic, but it plausibly
correlates with age, geographic access to physical infrastructure,
income, and digital literacy, dimensions that vary meaningfully across
South Africa\'s urban-rural and socioeconomic divides. A channel-based
segment could therefore function as an unintentional proxy for protected
or sensitive characteristics, even though channel was the only input
used. Mitigation: before any differentiated treatment is deployed by
segment, audit segment composition against age, geographic, and income
proxies, where lawfully available, to confirm no protected group is
systematically disadvantaged, and document this check as part of
campaign approval.

Automated profiling under POPIA Section 71**.** The
predicted_default_probability score is generated entirely by automated
processing and profiles creditworthiness directly, one of the categories
POPIA Section 71(1) explicitly names. Section 71 prohibits a decision
that results in legal consequences, or affects a data subject to a
substantial degree, being based solely on such automated profiling. If
this score were used to exclude a customer from an offer or flag them
for adverse treatment without human review, it would fall squarely
within what Section 71 restricts, unless a recognised exception under
Section 71(2) applies. Mitigation: any consequential decision, exclusion
from an offer, escalation, or review, must include human oversight
rather than fully automated action on the score alone, and the bank
should confirm a lawful basis before deploying this kind of profiling in
production, not only during internal testing.

**Reference**

Republic of South Africa (2013) *Protection of Personal Information Act
4 of 2013*. Government Gazette No. 37067, 26 November. Pretoria:
Government Printer.
