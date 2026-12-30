<script>
    import CodeBlock from "$lib/components/CodeBlock.svelte";
    import LearnMoreTip from "$lib/components/Tips/LearnMoreTip.svelte";
    import NoticeTip from "$lib/components/Tips/NoticeTip.svelte";
    import WarningTip from "$lib/components/Tips/WarningTip.svelte";
</script>

<article>
    <section>
        <h1>Compacting Chess</h1>

        <p>
            During the oral presentations for my Game AI class, one team showed
            how they made bots that plays chess. It was very interesting, but my
            brain got stuck on one question: <b>
                how much data do you need to represent a board
            </b>?
        </p>
        <p>
            In our current age, this question is, at this scale, very
            unnecessary. There are multiple ways to do it that will make it much
            better to use afterwards. But I was curious about the bit
            utilization, not much so about the usability afterwards.
        </p>
    </section>

    <section>
        <h2>Piece Representation</h2>

        <p>
            The first obstacle was to be able to identify the piece type. It is
            possible to represent the board in a 64 bits manner, but it would
            only tell you if there is a piece, not which one. To solve this, you
            start by enumerating the possible pieces:
        </p>
        <ul>
            <li>King</li>
            <li>Queen</li>
            <li>Rook</li>
            <li>Knight</li>
            <li>Bishop</li>
            <li>Pawn</li>
        </ul>
        <p>
            The data needs to have at least 6 values, one per piece type. The
            lowest amount of bits required to hold this is 3 bits. This allows
            for 8 possibles values.
        </p>
        <p>
            It is important to not forget about the <code>No Piece</code> type.
            Without it, every tile <b>needs</b> a piece. This leaves us with this
            dataset:
        </p>
        <!-- prettier-ignore -->
        <CodeBlock lang="txt">
Empty: 0b000
Pawn: 0b001
Knight: 0b010
Bishop: 0b011
Rook: 0b100
Queen: 0b101
King: 0b110
Unused: 0b111
        </CodeBlock>
        <LearnMoreTip>
            If the size of the data was <i>really</i> important, a better
            approach would be to use some sort of
            <a href="https://en.wikipedia.org/wiki/Huffman_coding">
                Huffman Coding
            </a> to encode the piece type. This would break other assumptions, but
            would be overall more space efficient.
        </LearnMoreTip>
    </section>

    <section>
        <h2>Team Representation</h2>

        <p>
            Now that we know what piece is on a tile, we want to know who owns
            it. Currently, we know there is a piece of a given type, but can't
            know if it is a white or black piece.
        </p>
        <p>
            Fortunately, there are only two teams: White and Black. Thus, it is
            possible to represent it with a single bit. This also allows us to
            neatly fit a single piece into a single nybble (4 bits).
        </p>
        <NoticeTip>
            The bit can realistically be used in both ways. There is no real
            improvement between if <code>1</code> means
            <code>This piece is white</code>
            and if it means <code>This piece is black</code>.
        </NoticeTip>
    </section>

    <section>
        <h2>Board Representation</h2>

        <p>
            Now that we know what piece is on a tile and of which color, we need
            to place them on the board. A standard Chess board is a square grid
            of <code>8</code> tiles in both directions, for a total of
            <code>64</code> tiles.
        </p>

        <p>
            In a more classic approach, you could represent the board as 64
            bytes, where each byte is one tile. However, since our tile is only
            4 bits, we can put two tiles into a single byte. This allows us to
            fit 64 tiles in only 32 bits.
        </p>
    </section>

    <section>
        <h2>Downsides</h2>

        <WarningTip>
            I will be talking purely on theory. In most computers, even small
            ones, the downsides aren't as bad as I make them seem. Computers
            have been optimized to do these operations.
        </WarningTip>

        <p>
            Although this method is space efficient, it is not exactly compute
            efficient. In a more classic approach, each tile would be store like
            this:
        </p>
        <!-- prettier-ignore -->
        <CodeBlock lang="csharp">
struct Tile
&lbrace;
    public bool IsWhite;
    public bool HasPiece;
    public byte PieceType;
&rbrace;
        </CodeBlock>
        <p>
            It is easy to use, but very space inefficient. Currently, 10 bits
            are used. However, padding will be added to make it a size of a
            power of 2. This leads to 6 extra bits added just for padding.
        </p>
        <p>
            Our representation allows us to save on that padding, but requires
            us to extract the data ourselves. For example, here is data named <code>
                D
            </code>: <code>0b1010</code>. To find our information, we need to do
            bitwise operations and apply bit masks. More specifically, we need
            to use one right bit shift (<code>&gt;&gt;</code>) and two masks (<code>
                D & 0b1
            </code>
            and <code>D & 0b111</code>) to read the data as a white knight.
        </p>
        <!-- prettier-ignore -->
        <CodeBlock lang="txt">
X for garbage data

Color:
    0b1010 >> 3 = 0bXXX1
    0bXXX1 & 0b1 = 0b1
    0b1 = White

Type:
    0b1010 & 0b111 = 0b010
    0b010 = Knight
</CodeBlock>
    </section>

    <section>
        <h2>Conclusion</h2>

        <p>
            By compacting the data of a Chess board, we were able to optimize
            the space from 1024 bits to 32 bits. This optimization speeds up any
            operation related to the board itself, including copying and
            storing.
        </p>
    </section>
</article>
