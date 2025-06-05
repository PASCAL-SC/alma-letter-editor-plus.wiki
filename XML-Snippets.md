This page will contain a list of XML snippets collected by the Ex Libris community (In most cases, posted online)
Remember that the XSL used in each snippet is letter-dependent due to not all XML is available to all letters. 

## Preferred Name with Fallback to Default
To display a user's preferred first name if available, otherwise default to their first name
https://www.carli.illinois.edu/products-services/i-share/letters/preferrednames
```
<xsl:choose>
  <xsl:when test="(/notification_data/receivers/receiver/user/preferred_first_name!='')">
    <xsl:value-of select="notification_data/receivers/receiver/user/preferred_first_name" />
  </xsl:when>
  <xsl:otherwise>
    <xsl:value-of select="notification_data/receivers/receiver/user/first_name" />
  </xsl:otherwise>
</xsl:choose>
```

## Customized Greeting with Preferred Names
To create a personalized greeting that uses preferred names when available

```
Dear 
<xsl:choose>
  <xsl:when test="(/notification_data/receivers/receiver/user/preferred_first_name!='')">
    <xsl:value-of select="notification_data/receivers/receiver/user/preferred_first_name" />
  </xsl:when>
  <xsl:otherwise>
    <xsl:value-of select="notification_data/receivers/receiver/user/first_name" />
  </xsl:otherwise>
</xsl:choose>
<xsl:text> </xsl:text>
<xsl:choose>
  <xsl:when test="(/notification_data/receivers/receiver/user/preferred_last_name!='')">
    <xsl:value-of select="notification_data/receivers/receiver/user/preferred_last_name" />
  </xsl:when>
  <xsl:otherwise>
    <xsl:value-of select="notification_data/receivers/receiver/user/last_name" />
  </xsl:otherwise>
</xsl:choose>,
```
This snippet constructs a greeting like "Dear John Smith," using preferred names when provided.
https://www.carli.illinois.edu/products-services/i-share/letters/preferrednames

## Conditional Message Based on Loan Limit
To display a message when a user has more than 100 items checked out
```
<xsl:if test="notification_data/loans_over_the_limit = 'true' ">
  <tr><td><i>Note: You currently have more than 100 items checked out. To see them all, log in to <xsl:call-template name="myAccountInLine" />.</i></td></tr>
</xsl:if>
```
This condition checks the `loans_over_the_limit` flag and displays a note accordingly
https://elglug.wordpress.com/wp-content/uploads/2020/03/glug19-hammons-almaletters.pdf

Shortened Due Date Reason
To explain why an item's due date was shortened
```
<xsl:choose>
  <xsl:when test="notification_data/item_loan/due_date_shortened_reason = 'RECALL' ">
    another user has requested the item.
  </xsl:when>
  <xsl:when test="notification_data/item_loan/due_date_shortened_reason = 'BOOKING' ">
    the normal loan period overlaps with a booking request.
  </xsl:when>
  <xsl:when test="notification_data/item_loan/due_date_shortened_reason = 'PATRON_EXPIRATION' ">
    your borrowing privilege expires before the normal due date.
  </xsl:when>
  <xsl:otherwise>
    of an undetermined reason. Please contact Circulation/Reserves for assistance.
  </xsl:otherwise>
</xsl:choose>
```
This provides context to patrons when due dates are adjusted.
https://elglug.wordpress.com/wp-content/uploads/2020/03/glug19-hammons-almaletters.pdf

## Customizing the "My Account" Link in Footer
To add a "My Account" link in the footer, define the following template in your `footer.xsl`
```
<xsl:template name="myAccountInLine">
  <a>
    <xsl:attribute name="href">@@email_my_account@@</xsl:attribute>
    @@my_account@@
  </a>
</xsl:template>
```
Then, call this template where you want the link to appear:
```<xsl:call-template name="myAccountInLine" />```

https://elglug.wordpress.com/wp-content/uploads/2020/03/glug19-hammons-almaletters.pdf

## Email a Specific Department Based on Location
Set email reply-to based on library location.
```
<xsl:choose>
  <xsl:when test="location_code='LAW'">
    <xsl:variable name="deptEmail" select="'lawcirc@liberty.edu'"/>
  </xsl:when>
  <xsl:otherwise>
    <xsl:variable name="deptEmail" select="'circ@liberty.edu'"/>
  </xsl:otherwise>
</xsl:choose>
```
https://el-una.org/wp-content/uploads/2021/05/ELUNA2021_AlmaLetters.pdf

## FulOutOverdueLetter – Add Static Text Warning for Blocks
```
<xsl:if test="user_block='true'">
  <p><b>Note:</b> Your library account is currently blocked. Please return overdue materials or contact the library.</p>
</xsl:if>
```
https://www.orbiscascade.org/file_viewer.php?id=5321
