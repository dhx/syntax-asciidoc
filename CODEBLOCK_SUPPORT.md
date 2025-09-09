# AsciiDoc Code Block Support

This document describes the code block support added to the XWiki AsciiDoc syntax parser.

## Overview
The parser now supports all standard AsciiDoc code block formats:

### Supported Formats

1. **Listing Blocks** (four dashes):
   ```asciidoc
   ----
   System.out.println("Hello World");
   ----
   ```

2. **Source Blocks with Language**:
   ```asciidoc
   [source,java]
   ----
   public class Test {}
   ----
   ```

3. **Source Blocks without Language**:
   ```asciidoc
   [source]
   ----
   echo "hello"
   ----
   ```

4. **Literal Blocks** (four dots):
   ```asciidoc
   ....
   Preserves   spacing
   ....
   ```

## Implementation
All code blocks are converted to XWiki MacroBlocks using the "code" macro:
- Language information is preserved as parameters when available
- Content formatting is maintained exactly as provided
- Compatible with existing XWiki code highlighting features

## Testing
Comprehensive test cases are provided in `src/test/resources/asciidoc10/specific/codeblock/`
covering all supported formats and edge cases.