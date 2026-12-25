
module synchronous_fifo #(
    parameter DATA_WIDTH = 8,
    parameter FIFO_DEPTH = 16,
    parameter ADDR_WIDTH = 4
)(
    input wire clk,
    input wire rst,
    input wire wr_en,
    input wire rd_en,
    input wire [DATA_WIDTH-1:0] data_in,
    output reg [DATA_WIDTH-1:0] data_out,
    output wire full,
    output wire empty
);

reg [DATA_WIDTH-1:0] fifo [0:FIFO_DEPTH-1];

reg [ADDR_WIDTH-1:0] wr_ptr;
reg [ADDR_WIDTH-1:0] rd_ptr;

reg [ADDR_WIDTH:0] count;

assign full  = (count == FIFO_DEPTH);
assign empty = (count == 0);

always @(posedge clk) begin
    if (rst) begin
        wr_ptr <= 0;
        rd_ptr <= 0;
        count  <= 0;
        data_out <= 0;
    end
    else begin

        case ({wr_en && !full, rd_en && !empty})

            2'b10: begin
                fifo[wr_ptr] <= data_in;
                wr_ptr <= wr_ptr + 1'b1;
                count <= count + 1'b1;
            end

            2'b01: begin
                data_out <= fifo[rd_ptr];
                rd_ptr <= rd_ptr + 1'b1;
                count <= count - 1'b1;
            end

            2'b11: begin
                fifo[wr_ptr] <= data_in;
                data_out <= fifo[rd_ptr];
                wr_ptr <= wr_ptr + 1'b1;
                rd_ptr <= rd_ptr + 1'b1;
            end

            default: begin
                count <= count;
            end

        endcase
    end
end

endmodule
