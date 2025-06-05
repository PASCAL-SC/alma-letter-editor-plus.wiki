# How to Use the Condition Builder

The Condition Builder is a tool built into the Alma Letter Editor Plus that enables you to easily construct XSL conditional logic without needing to manually write XSLT code.

## Opening the Condition Builder
While editing a letter, you should see the condition builder button near the top middle of the screen.

![Preview of Condition Builder Button](https://raw.githubusercontent.com/PASCAL-SC/alma-letter-editor-plus/blob/main/.github/assets/navBarCHighlight.png)

The rest of the screen will gray out, and the builder will appear as a centered panel.

# Condition Types Available

* If Statement: Tests a single condition. If true, the inner code executes.
* Choose/When/Otherwise: Allows testing multiple conditions with fallback logic.
* For-Each: Loops over repeated XML elements.
* Value-Of: Outputs the value of a specific node.
* Sort: Specifies sort order when looping.

## Building a Condition

* Click any condition type from the left sidebar.

![Preview of Condition Builder Conditions](https://raw.githubusercontent.com/PASCAL-SC/alma-letter-editor-plus/blob/main/.github/assets/navBarCHighlight.png)

The middle pane will populate with a code template.

![Preview of Condition Builder Conditions](https://raw.githubusercontent.com/PASCAL-SC/alma-letter-editor-plus/blob/main/.github/assets/conBuilderIfState.png)

Click the XML node button to choose a node path from the right-hand XML tree.

![Preview of Condition Builder Conditions](https://raw.githubusercontent.com/PASCAL-SC/alma-letter-editor-plus/blob/main/.github/assets/conBuilderXMLBtn.png)

Use the dropdown to pick an operator (=, !=, <, etc.). This is so you can compare selected text to the XML node you chose.
Type a value into the text field to be the comparison text.
* For example, notifcation_data/user/user_group = 'student'. This way you can make your if statement do something if specifically if the user_group for the letter is a student.

Your XSL code preview updates as you build.
Click "Copy to Clipboard" when done.
Paste into the editor as needed.

📄 Notes

You can use multiple conditions by copying multiple snippets.

You can remove the operator and value if you're just checking for node existence.

Clicking Cancel will close the builder and return you to the editor.

☕ Example Output

If Statement

```
<xsl:if test="user_group = 'student'">
  <!-- do something for students -->
</xsl:if>
```

Choose/When/Otherwise
```
<xsl:choose>
  <xsl:when test="user_group = 'faculty'">Faculty content</xsl:when>
  <xsl:otherwise>Everyone else</xsl:otherwise>
</xsl:choose>
```