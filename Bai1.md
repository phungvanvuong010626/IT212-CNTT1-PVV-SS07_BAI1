BÀI 1: PHÂN TÍCH & LỰA CHỌN (PROMPT VIẾT HÀM/CODE SNIPPET THEO MÔ TẢ)
Đáp án lựa chọn

Chọn: Phương án B

Phân tích vì sao phương án B tối ưu nhất

Phương án B đầy đủ các cấu phần kỹ thuật:

1. Input

Xác định rõ đầu vào là chuỗi XML chứa các trường:

id
amount
status 2. Processing

Mô tả chi tiết logic xử lý:

Parse XML bằng DOM hoặc SAX Parser.
Kiểm tra amount > 0.
Kiểm tra id không null hoặc rỗng.
Ném InvalidTransactionException nếu dữ liệu không hợp lệ.
Bắt lỗi XML sai định dạng. 3. Output

Xác định rõ đầu ra:

List<TransactionDTO>

với:

record TransactionDTO(
String id,
double amount,
String status
) 4. Language

Ràng buộc rõ:

Java 17
Thư viện XML chuẩn của Java
Dry-run CoT

Prompt yêu cầu:

Viết pseudocode.
Dry-run với XML lỗi thiếu thẻ </id>.
Giải thích cách bắt lỗi.
Sau đó mới sinh code.

Điều này giúp AI suy luận trước khi lập trình, giảm nguy cơ sai logic.

Loại trừ các phương án còn lại
Phương án A
Viết hộ tôi một hàm Java đọc chuỗi XML giao dịch...

Nhược điểm:

Không mô tả cấu trúc XML.
Không chỉ định Java version.
Không chỉ định cách xử lý lỗi parse XML.
Không yêu cầu kiểm tra đầy đủ điều kiện biên.

=> AI dễ suy đoán sai.

Phương án C
Sử dụng Java Stream API song song...

Nhược điểm:

Stream API không phù hợp cho XML Parsing.
Yêu cầu bỏ qua dòng lỗi làm mất dữ liệu.
Tự động lưu database không nằm trong yêu cầu.
Có nguy cơ bỏ sót giao dịch lỗi thay vì ném exception.

=> Sai mục tiêu nghiệp vụ.

Mã nguồn Java
import org.w3c.dom.\*;
import org.xml.sax.SAXException;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;

import java.io.ByteArrayInputStream;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;

record TransactionDTO(
String id,
double amount,
String status
) {}

class InvalidTransactionException extends RuntimeException {

    public InvalidTransactionException(String message) {
        super(message);
    }

}

public class TransactionParser {

    public static List<TransactionDTO> parseTransactions(
            String xml) {

        try {

            List<TransactionDTO> result =
                    new ArrayList<>();

            DocumentBuilderFactory factory =
                    DocumentBuilderFactory.newInstance();

            DocumentBuilder builder =
                    factory.newDocumentBuilder();

            Document document =
                    builder.parse(
                            new ByteArrayInputStream(
                                    xml.getBytes(
                                            StandardCharsets.UTF_8)));

            NodeList transactions =
                    document.getElementsByTagName(
                            "transaction");

            for (int i = 0;
                 i < transactions.getLength();
                 i++) {

                Element element =
                        (Element) transactions.item(i);

                String id =
                        element.getElementsByTagName("id")
                                .item(0)
                                .getTextContent();

                double amount =
                        Double.parseDouble(
                                element.getElementsByTagName(
                                                "amount")
                                        .item(0)
                                        .getTextContent());

                String status =
                        element.getElementsByTagName(
                                        "status")
                                .item(0)
                                .getTextContent();

                if (id == null || id.isBlank()) {
                    throw new InvalidTransactionException(
                            "Transaction id is invalid");
                }

                if (amount <= 0) {
                    throw new InvalidTransactionException(
                            "Amount must be greater than 0");
                }

                result.add(
                        new TransactionDTO(
                                id,
                                amount,
                                status));
            }

            return result;

        } catch (ParserConfigurationException |
                 SAXException |
                 java.io.IOException e) {

            throw new InvalidTransactionException(
                    "Invalid XML format: "
                            + e.getMessage());

        } catch (NumberFormatException e) {

            throw new InvalidTransactionException(
                    "Invalid amount value");
        }
    }

}
