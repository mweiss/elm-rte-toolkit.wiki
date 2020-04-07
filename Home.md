This wiki goes over some of the concepts in the Rich Text Editor Toolkit.

## Introduction

Rich Text Editor Toolkit is an Elm package that provides a set of tools for building rich text editors with `contenteditable`.
The editor's model is not straight HTML, but a custom data structure that contains elements that you define.  All updates go through a validation and reduction process to make sure that it's always as you expect.

This package is **not** a drop in rich text editor.  It's a package you use to write your own rich text editors.  It is inspired by frameworks like Trix, DraftJS, and most of all, ProseMirror.  If you're familiar with that library, then some of these concepts should look familiar.

The main module of the package is `RichText.Editor`, which has the model, update, and view methods for an editor.
Here's a code snippet that shows the main entry points for the editor.  Modules used in the model can be found in in `RichText.Model`.  Modules used in the config can be found in `RichText.Config`.

```elm
-- Imports the main methods required by the editor
import RichText.Editor exposing (config, init, update, view, Config, Editor)
import RichText.Commands exposing (defaultCommandMap)
import RichText.Config.Decorations exposing (emptyDecorations)
import RichText.Definitions exposing (markdown)
import RichText.Model.Element as Element
import RichText.Model.Node
    exposing
        ( Block
        , Children(..)
        , Inline(..)
        , block
        , blockChildren
        , inlineChildren
        , plainText
        )
...

type MyMsg
   = InternalMsg Message | ...

myConfig : Config
myConfig =
   config
       { decorations = emptyDecorations
       , commandMap = defaultCommandMap
       , spec = markdown
       , toMsg = InternalMsg
            }

docNode : Block
docNode =
    block
        (Element.element doc [])
        (blockChildren <|
            Array.fromList
                [ block
                    (Element.element paragraph [])
                    (inlineChildren <| Array.fromList [ plainText "Hello world" ])
                ]
        )

myModel : Model
myModel = { editor = init <| State.state docNode Nothing }

myView : Editor -> Html Msg
myView model = Editor.view myConfig model.editor****

myUpdate : Msg -> Model -> ( Model, Cmd Msg )
myUpdate msg model =
    case msg of
        InternalMsg internalEditorMsg ->
            ( { editor = update cfg internalEditorMsg model.editor }, Cmd.none )
```

For a real example, see the demo [editor](https://github.com/mweiss/elm-rte-toolkit/blob/master/demo/src/Editor.elm).

## Editor contents

Rich Text Editor Toolkit has its own data structure and types to represent content in your editor.

### Structure

An editor consists of two different groups of nodes, `Block` and `Inline`.  They can be found in the `RichText.Model.Node` module.  `Block` nodes represent heirarchical content like tables, nested lists, and block quotes.  `Inline` nodes represent flat contents with metadata for styles attached in the form of marks.

`Block` nodes can be split into three different types: `block` nodes which are `Block` nodes with `Block` children like blockquotes, lists, and tables, `text block` nodes which are `Block` nodes with `Inline` children like paragraphs and headers, and block leaves which are blocks with no children like horizontal rules or charts/figures.

There are two types of `Inline` nodes: inline elements and text.  An `InlineElement` is a thing like an inline images and line breaks.  `Text` is a piece of text.  All inline nodes can have marks attached, which is metadata that adds markup to a node.

Here's a diagram of what the editor state looks like of a sample document with block, textblock, and text nodes with marks.  It also shows what the rendered document looks like:

[[/images/editorVsDom.png|Editor state vs dom state]]

### Specification

## State

## Commands and transforms

## Decorations