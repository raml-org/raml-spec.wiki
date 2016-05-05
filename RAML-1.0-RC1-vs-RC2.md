This section highlights the main differences between RC1 and RC2. It only covers the features that has been either changed or added; nothing else. So clarification issues that has been introduced in RC2 or, for example, the fact that including a library using `uses` behaves differently internally inside a RAML processor in RC2 are not part of this.

<table>
  <thead>
    <tr>
      <th>Feature</th>
      <th>RC1</th>
      <th>RC2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top" style="padding: 15px;">Resource Type Parameters</td>
      <td valign="top" style="padding: 15px;">
        Defining an optional method in a resource type plus a parameter somewhere in its node hierarchy, forced you to declare the parameter when that resource type is being used, even if the method is not explicitly used.
        <p></p>
        So the following was not valid in RC1:
        <pre>
resourceTypes:
  collection:
    get?:
      Description: &lt;&lt;TextAbout&gt;&gt;
/resource:
  type: collection
  # invalid bc missing &lt;&lt;TextAbout&gt;&gt;
        </pre>
      </td>
      <td valign="top" style="padding: 15px;">
        When an optional method is not explicitly declared in a resource; the parameter does not have to be defined.
        <p></p>
        The following is fully valid in RC2:
        <pre>
resourceTypes:
  collection:
    get?:
      Description: <<TextAbout>>
/resource:
  type: collection
  # valid since ‘get’ is not declared explicitly
        <pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">XML and JSON Schemas in RAML Types</td>
      <td valign="top" style="padding: 15px;">
      RC1 did not really restrict to define XML or JSON schemas in any place inside the RAML type declaration hierarchy. You could even mix them all together in the same type.
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 is more clear about the fact that you can’t add additional facets other than <code>example</code>, <code>annotations</code>, and description to types that are defined with XML or JSON schemas. Those type are also not allowed to take part in any type expression. Hence you can’t mix them.
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Value of the `type` facet.</td>
      <td valign="top" style="padding: 15px;">
      You could not have a type declaration as the value of `type`, or include it from an external source.
      <p></p>
      So the following is invalid in RC1:
      <pre>
types:
  Next:
    type:
      properties:
        another: string
    properties:
      name: string
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      With regards to a consistent approach throughout the specification and how we handle different types/schemas, RC2 allows to define a type declaration inside the `type` facet.
      <p></p>
      So the following is valid in RC2:
      <pre>
types:
  Next:
    type:
      properties:
        another: string
    properties:
      name: string
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Facets</td>
      <td valign="top" style="padding: 15px;">
      RC1 spec restricted facets to object types only.
      </td>
      <td valign="top" style="padding: 15px;">
      Facets in RC2 can be defined on object, any scalar, or array type.
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Map Types</td>
      <td valign="top" style="padding: 15px;">
      RC1 defined a map type and a shortcut for that <code>number{}</code>.
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 removed that since that was a leftover and actually related to additional properties.
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Referencing Libraries</td>
      <td valign="top" style="padding: 15px;">
      In RC1, referencing libraries using <code>uses</code> was restricted to only a sub-set of fragments and you were able to use <code>uses</code> inline in, for example, trait and resource type definition.
      <p></p>
      So the following example is valid RC1:
      <pre>
resourceTypes:
  collection:
    uses:
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      In RC2, <code>uses</code> is only allowed at the root-level of every fragment.
      <p></p>
      So the following example is invalid in RC2:
      <pre>
resourceTypes:
  collection:
    uses: # invalid, not root-level
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Using Discriminator</td>
      <td valign="top" style="padding: 15px;">
      In RC1, you were able to define the <code>discriminator</code> on union types, and also <code>discriminator</code> and <code>discriminator</code> in a body.
      <p></p>
      So in RC1 the following is fully valid:
      <pre>
application/json:
   type: Phone | Notebook
   discriminator: kind
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 removes the support for the following:
      <ul>
        <li><code>discriminator</code> facet on union types</li>
        <li><code>discriminator</code> and <code>discriminatorValue</code> on non global type definitions</li>
      </ul>
      The following is not valid in RC2:
      <pre>
application/json:
   type: Phone | Notebook
   discriminator: kind
      </pre>
      However the following is fully valid in RC2:
      <pre>
types:
  Person:
    type: object
    discriminator: kind
    properties:
      kind: string
      name: string
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;"><code>xml</code> facet</td>
      <td valign="top" style="padding: 15px;">
      n/a
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 adds an additional <code>xml</code> facet to type declarations to support use cases that needs to serialize XML instances.
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Support for inline definitions of traits, resource types, and security schemes</td>
      <td valign="top" style="padding: 15px;">
      In RC1, and also 0.8, you could define traits, resource types, and security  schemes inline w/o using global definitions.
      <p></p>
      For example, that is fully valid:
      <pre>
/users:
  type: !include types/collectionBase.raml
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      In RC2, you are not allowed to do inline declaration of traits, resource types, and security schemes anymore. Only references to global definitions are possible.
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Simplified inheritance rules</td>
      <td valign="top" style="padding: 15px;">
      RC1 is really strict on how inheritance works for types.
      <p></p>
      So the following example is invalid in RC1:
      <pre>
types:
  Number1:
   type: number
   minimum: 4
  Number2:
   type: number
   maximum: 10
  Number3: [ Number1, Number2]
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 has more simplistic rules and allows a bit more freedom on inheritance.
      <p></p>
      The following example is valid in RC2:
      <pre>
types:
  Number1:
   type: number
   minimum: 4
  Number2:
   type: number
   maximum: 10
  Number3: [ Number1, Number2]
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Question Mark in type property names</td>
      <td valign="top" style="padding: 15px;">
      n/a
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 introduces mechanism to allow the question mark `?` to be part of the property name, and not only to indicate that the property is optional.
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Additional properties
      (pattern properties)</td>
      <td valign="top" style="padding: 15px;">
      In RC1, pattern, or additional, properties can be defined using `[]` or with a pattern between the open and closed brackets to restrict the names for the additional patterns.
      <p></p>
      For example, the following is fully valid in RC1:
      <pre>
types:
  Person:
    properties:
      a: string
      [a]: number
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      In RC2, we changed the syntax from `[]` to `//` since that introduced conflicts with YAML, but also clarified restrictions.
      <p></p>
      So the following example is valid:
      <pre>
types:
  Person:
    properties:
      a: string
      //: number
      </pre>
      But, the next example is invalid since the pattern property matches to an existing property name:
      <pre>
types:
  Person:
    properties:
      a: string
      /a/: number
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Mutual Exclusiveness between schema and type</td>
      <td valign="top" style="padding: 15px;">
      RC1 did not explicitly state that <code>schema</code> and <code>type</code> are mutually exclusive.
      <p></p>
      So the following could be done w/o any problems:
      <pre>
types:
  Person:
    schema:
    type: object
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 explicitly states that <code>schema</code> and <code>type</code> are mutually exclusive.
      <p></p>
      The following is invalid in RC2:
      <pre>
types:
  Person:
    schema:
    type: object
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Syntax for global definitions such as trait, resource types, and security schemes</td>
      <td valign="top" style="padding: 15px;">
      In RC1, the syntax to declare a resource type, trait, or a security scheme was either a sequence (like in 0.8) or map (new in 1.0).
      <p></p>
      So you could do either:
      <pre>
resourceTypes:
  - collection: # sequence
      description: fkdshfkldfg
      </pre>
      or
      <pre>
resourceTypes:
  collection: # map
    description: fkdshfkldfg
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      To create a more consistent approach that fits into 1.0 in general, RC2 removes the ability to define sequences and only concentrates on maps.
      <p></p>
      Valid:
      <pre>
resourceTypes:
  collection: # map
    description: fkdshfkldfg
      </pre>
      With that change, RC2 also not allows for any composition since that could only be done using sequences. For example the following is invalid:
      <pre>
resourceTypes:
  - others: !include file.raml
  - collection: # sequence
      description: fkdshfkldfg
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Inheritance of traits</td>
      <td valign="top" style="padding: 15px;">
      In RC1, a trait was not able to inherit properties from another trait.
      <p></p>
      So the following example is invalid in RC1:
      <pre>
traits:
  test:
    is: [ pageable ]
  pageable:
    headers:
      asynch:
        properties:
          name: string
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 allows a trait to also inherit from another trait.
      <p></p>
      The following is valid in RC2:
      <pre>
traits:
  test:
    is: [ pageable ]
  pageable:
    headers:
      asynch:
        properties:
          name: string
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Optional Properties in resource types and traits</td>
      <td valign="top" style="padding: 15px;">
      RC1 allowed any property inside a trait and resource type to be declared as optional.
      <p></p>
      That is valid in RC1:
      <pre>
      traits:
        pageable:
          headers?:
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 does only allow to declare a method in a resource type to be optional.
      <p></p>
      That is invalid in RC2:
      <pre>
traits:
  pageable:
    headers?:
      </pre>
      And only the following is valid:
      <pre>
resourceTypes:
  corpResource:
    post?:
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Mark Relative URI as optional</td>
      <td valign="top" style="padding: 15px;">
      RC1 stated that a relative URI is required.
      <p></p>
      (bug)
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 fixes that and relative URI’s are optional now.
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Remove <code>allowMultiple</code> facet from an annotation type declaration</td>
      <td valign="top" style="padding: 15px;">
      RC1 defines an additional facet called <code>allowMultiple</code> for annotation type declarations.
      <p></p>
      The following is valid in RC1:
      <pre>
annotationTypes:
  test:
    allowMultiple: true
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 removes the <code>allowMultiple</code> facet from any annotation type declaration since multiple keys with the same name are not allowed in YAML.
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;"><code>parameter</code> facet on traits or resource types</td>
      <td valign="top" style="padding: 15px;">
      RC1 introduced an additional optional facet called <code>parameter</code>.
      </td>
      <td valign="top" style="padding: 15px;">
      In RC2, we removed the <code>parameter</code> facet since it has never been really applied.
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Documentation facets in Security Schemes</td>
      <td valign="top" style="padding: 15px;">
      In RC1, you are allowed to define a <code>displayName</code> and <code>description</code> inside the <code>describeBy</code> facet of a security scheme.
      <p></p>
      The following is valid in RC1:
      <pre>
securitySchemes:
  test:
    type: x-{other}
    describedBy:
      displayName: something
      description: something
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      In RC2, we removed <code>displayName</code> and <code>description</code> from <code>describeBy</code> and only added <code>displayName</code> to the security scheme node.
      <p></p>
      The only valid example in RC2 is:
      <pre>
securitySchemes:
  test:
    type: x-{other}
    displayName: something
    describedBy:
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Examples/Example</td>
      <td valign="top" style="padding: 15px;">
      RC1 added new capabilities to define multiple examples following the syntax below.
      <pre>
types:
  Org:
    type: object
    properties:
      name: string
      address?: string
    examples:
      acme:
        content:
          name: Acme
      softwareCorp:
        content:
          name: Software Corp
          address: 35 Central Street
      </pre>
      Or
      <pre>
types:
  Org:
    type: object
    properties:
      name: string
      address?: string
    Examples: # using sequences w/o keys (ids)
      - content:
          name: Acme
      - content:
          name: Software Corp
          address: 35 Central Street
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      In RC2 we made the syntax more consistent with the overall RAML 1.0 specification and replaced <code>content</code> with <code>value</code> and also removed sequences. It’s also optional to use <code>value</code> and should only be used if you have to add additional facets to your definition such as <code>strict</code> or an <code>annotation</code>.
      <p></p>
      So any example in examples has a unique identifier.
      <p></p>
      The following examples are valid in RC2 now:
      <pre>
types:
  Org:
    type: object
    properties:
      name: string
      address?: string
    examples:
      acme:
        name: Acme
      softwareCorp:
        value:
          name: Software Corp
          address: 35 Central Street

-----

example:
  height: 12
  width: 4

-----

example:
  (pii): true
  strict: false
  value:
    height: 12
    width: 4
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Default Media Types</td>
      <td valign="top" style="padding: 15px;">
      In RC1 you could define a single default media type.
      <pre>
#%RAML 1.0
title: Stormpath REST API
version: v1
mediaType: application/json
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      In RC2 you are able to define multiple default media types either using a single string if it’s only one or a sequence of media type strings.
      <p></p>
      The following examples are both valid in RC2:
      <pre>
#%RAML 1.0
title: Stormpath REST API
version: v1
mediaType: application/json

----

#%RAML 1.0
title: Stormpath REST API
version: v1
mediaType: [ application/json, application/xml ]
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Referencing Overlays and Extensions to its parent RAML</td>
      <td valign="top" style="padding: 15px;">
      In RC1, we introduced the facet <code>masterRef</code> is used to reference to a root RAML document, or to another overlay or extension.
      <p></p>
      The following is valid in RC1:
      <pre>
#%RAML 1.0 Overlay
masterRef: librarybooks.raml
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      To make language more consistent inside the specification, we renamed <code>masterRef</code> to <code>extends</code> in RC2.
      <p></p>
      The following is valid in RC2:
      <pre>
#%RAML 1.0 Overlay
extends: librarybooks.raml
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Annotating scalar values</td>
      <td valign="top" style="padding: 15px;">
      n/a
      </td>
      <td valign="top" style="padding: 15px;">
      In RC2 we added the support to also annotate scalar valued node such as <code>baseUri</code> or <code>example</code>.
      <p></p>
      The following examples are both valid in RC2:
      <pre>
baseUri: http://www.example.com/api

-----

baseUri:
  value: http://www.example.com/api
      </pre>
      That ability would support use cases like:
      <pre>
baseUri:
  value: http://www.example.com/api
  (redirectable): true
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;"><code>displayName</code> at the root-level of a RAML document</td>
      <td valign="top" style="padding: 15px;">
      In RC1 you were able to define <code>displayName</code> at the root-level of a RAML document.
      <pre>
#%RAML 1.0
title: Book Library API
displayName: fjdhs
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      The support in RC1 was clearly a bug and has been fixed by removing <code>displayName</code> at this level.
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Date Type</td>
      <td valign="top" style="padding: 15px;">
      RC1 defines a <code>date</code> scalar type using the following syntax:
      <pre>
types:
  DateOfBirth:
    type: date
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 adds better support for different scenarios defining a date inside a type and adds
      <p></p>
      date-only
      time-only
      datetime-only
      datetime
      <p></p>
      The <code>date</code> type has been removed in favour for <code>datetime</code> in RC2.
      <p></p>
      The following is a valid example:
      <pre>
types:
  DateOfBirth:
    type: datetime
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Including Libraries</td>
      <td valign="top" style="padding: 15px;">
      In RC1, you are able to include libraries using <code>uses</code>. The value is a map where each key defines a namespace for a library and the value is a library file that will be included.
      <p></p>
      The following is an example to do that in RC1:
      <pre>
#%RAML 1.0
title: Main API

uses:
  types-lib: !include lib-types.raml
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      In RC2, we changed the behaviour of <code>uses</code> in general to be more close to <code>required</code> and with that we had to change the syntax of pointing to the library file. This included removing <code>!include</code> since its behaviour is different.
      <p></p>
      The following is an example in RC2:
      <pre>
#%RAML 1.0
title: Main API

uses:
  types-lib: lib-types.raml
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Mutual Exclusiveness between schemas and types</td>
      <td valign="top" style="padding: 15px;">
      RC1 did not explicitly state that <code>schemas</code> and <code>types</code> are mutually exclusive.
      <p></p>
      So the following could be done w/o any problems:
      <pre>
types:
schemas:
      </pre>
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 explicitly states that <code>schemas</code> and <code>types</code> are mutually exclusive.
      <p></p>
      The following is invalid in RC2:
      <pre>
types:
schemas:
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Support for null-valued properties</td>
      <td valign="top" style="padding: 15px;">
      RC1 only partially had support for properties w/o values. That is reflected inside annotations that could be expressed in the following way:
      <pre>
annotationTypes:
  deprecated: # default type = string

/resource:
  (deprecated):
      </pre>
      As you can see the annotation has no value. RC1 did not state what the actual value is. Is it an empty string? Is it something else?
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 introduces another type <code>null</code> that can be used to express null-valued properties.
      <p></p>
      The following is an example of that in RC2:
      <pre>
annotationTypes:
  deprecated: null
  testHarness: null | string
  badge: string? # equivalent to null | string
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Add signatures support in OAuth 1.0</td>
      <td valign="top" style="padding: 15px;">
      n/a
      </td>
      <td valign="top" style="padding: 15px;">
      In RC2 we added an additional node <code>signatures</code> to an OAuth 1.0 security scheme declaration. The available signatures are restricted to:
      <ul>
        <li>HMAC-SHA1</li>
        <li>RSA-SHA1</li>
        <li>PLAINTEXT</li>
      </ul>
      An example:
      <pre>
securitySchemes:
  oauth_1_0:
    type: OAuth 1.0
    settings:
      requestTokenUri: ...
      authorizationUri: ...
      tokenCredentialsUri: ...
      signatures: [ 'HMAC-SHA1', 'PLAINTEXT' ]
      </pre>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Renamed authorization grants</td>
      <td valign="top" style="padding: 15px;">
      In RC1 authorization grants were taken directly from 0.8 and re named like the following:
      <ul>
        <li>code</li>
        <li>token</li>
        <li>owner</li>
        <li>credentials</li>
      </ul>
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 renames the available authorization grants for more clarity what each does and also so that they reflect the OAuth 2.0 spec:
      <ul>
        <li>authorization_code</li>
        <li>password</li>
        <li>client_credentials</li>
        <li>implicit</li>
        <li>any absolute URI</li>
      </ul>
      </td>
    </tr>
    <tr>
      <td valign="top" style="padding: 15px;">Clarity on OAuth 2.0 Authorization Endpoint URI</td>
      <td valign="top" style="padding: 15px;">
      In RC1, an <code>authorizationUri</code> was mandatory regardless what grant types have been used. That’s not correct according to the OAuth 2.0 spec.
      </td>
      <td valign="top" style="padding: 15px;">
      RC2 restricts the declaration of the <code>authorizationUri</code> to be mandatory only when using either <code>authorization_code</code> or <code>implicit</code> grant type.
      </td>
    </tr>
  </tbody>
</table>

RC2 also introduced other major changes to the type system which are not mentioned in the table above, for example, how a type instance gets validated or in general validation of types. These changes are more about content and defining validation rules which are difficult to compare with the previous RC1 version.

The full list of all changes for RC2 can be viewed [here](https://github.com/raml-org/raml-spec/issues?q=is%3Aissue+label%3Araml10-rc2+-label%3Ainvalid+milestone%3A%22RAML+1.0%22+is%3Aclosed).