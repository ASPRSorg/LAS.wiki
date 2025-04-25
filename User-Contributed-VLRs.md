## Intro

This page is a registry for user-contributed Variable Length Records (VLRs). They are provided for
informational purposes with the following key objectives:

1. Assist users of LAS files in their interpretation of unknown VLRs to increase value of LAS metadata.
2. Prevent proliferation of VLRs with similar or identical purpose.
3. Encourage collaboration between developers in the remote sensing community.

No warranty of accuracy or completeness is given or implied.

This page is organized by VLR Key value, in alphabetical order. All content is provided by the owner of
each VLR Key. The VLR Key list is available [here](https://www.asprs.org/misc/las-key-list.html).
Anyone may claim a VLR Key for their own use by submitting a request on the provided form.

## BayesMap

BayesMap owns several software packages that write custom LAS VLRs. VLRs are divided by application.

### StripAlign

| User ID     | Record ID  | Length | VLR Description                   | Long Description                                      |
|-------------|------------|--------|-----------------------------------|-------------------------------------------------------|
| BayesMap    | 4001       | 32     | PROCESSING                        | A string of characters summarizing the geometric correction applied to the data (see manual for more). |
| BayesMap    | 3002       | 32     | PREVIOUS GENERATING SOFTWARE      | StripAlign replaces the generating software string, but it saves a copy of the original one. |

## COPC

Placeholder text for Howard

## LASF_Spec

The `LASF_Spec` VLR Key is owned by the ASPRS LAS Working Group (LWG).
VLRs managed by the LWG are documented on the [Standard VLRs](https://github.com/ASPRSorg/LAS/wiki/Standard-VLRs)
wiki page.
