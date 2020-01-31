 Emacs

    C (Ctrl), M (Alt), S (shift)

        e.g., C-x C-f

    Command
        [ input content ], e.g., [10]

            e.g., C-u [10] C-p
            First, press Ctrl and u, release the keys, then input 1 and 0, finally press Ctrl and p, meaning moving the pointer up to 10 lines from the existing position.

        <RET> indicates 'ENTER'
    Frequently used shortcut:
        File

            Open file C-x C-f [path/file] <RET>
            Save file C-x C-s
            Exit C-x C-c

        Move

            by letter C-b/f
            by line C-n/p
            by word M-b/f
            To line head/end C-a/e To line head without space M-m
            Doc head/end M-S-< M-S->
            C-M-f / C-M-b jump to the paired parenthesis

        Select

            line C-S-n/p
            line head/end C-S-a/e
            letter C-S-b/f
            word M-S-b/f
            select all C-x h

        Edit

            Copy M-w
            Cut C-w
            Paste C-y

        Search

            forward C-s
            backward C-r

        undo/redo

            undo C-/
            redo C-g C-/
            Cancel last command C-g

        Window and Buffer

            Window is a Emacs window, Emacs can have multiple windows simultaneously in the same Frame, such as side by side, up and down. Buffer is the content of the window, such as the opened file content. Usually, one Buffer is showing on one Window, but multiple buffers may exist behind the Window. One can switch among Buffers on one Window, and can also open or close specific Buffer. Additionally, the Window can be created or killed separately.

            Window

                Close other windows except current active window C-x 1
                side by side windows C-x 3
                up down windows C-x 2
                bounce among windows C-x o
                close current window C-x 0

            Buffer

                List all buffers in a new window C-x C-b
                Switch among buffers C-x <left> / <right>
                close a buffer named 'xxx' C-x k xxx <RET>
                close current buffer C-x k <RET>

        change font size

            C-x C-- decrease
            C-x C-+ increase

        Run function

            M-x [function name] <RET>
            show line number M-x linum-mode
            pair parenthesis M-x electric-pair-mode
            Set shortcut -> jump to the target line:
            built-in function: M-g
            custom go-to for reference:
            M-x global-set-key <RET>
            C-c j <RET>
            goto-line

        Start debug (GDB)

            C-c m d

