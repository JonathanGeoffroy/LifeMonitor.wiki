# Model classes

In order to use REST helpers, each class in the model must respect the following format: 

* each json field is an attribute with exactly the same name,
* each attribute has getter and setter,
* empty constructor (no parameters),
* no method starting with "get" or "set" except for getters and setters.

## Example : 

    public class Medicine {
        private int id;

        public Medicine(){}

        public String getId() {
            return id;
        }

        public void setId(String id) {
            this.id = id;
        }
    }

# Enum classes

If it's an Enum class, it must respect the following format:

* constants must have exactly the same name as json fiels, but with capital letters,
* translations must be in `strings.xml` and references must be `R.string.<translationId>`,
* enum class must have its own deserializer, which is given in an annotation of the class.

Then the deserializer must respect the following format:

* class must extend `JsonDeserializer<YourClass>`,
* class must override `deserialize()` method,
* in this method, use `jp.readValueAs` to get the json field, and `valueOf` to instanciate your enum class.

## Example:

Model class:

    @JsonDeserialize(using = ShapeDeserializer.class)
    public enum Shape {
        PILLS(R.string.pills),

        private int resId;

        private Shape(int resId) {
            this.resId = resId;
        }
    }

Deserializer:

    public class ShapeDeserializer extends JsonDeserializer<Shape> {

        public ShapeDeserializer() {
            super();
        }

        @Override
        public Shape deserialize(JsonParser jp, DeserializationContext ctxt) 
                throws IOException, JsonProcessingException {
            String shape = jp.readValueAs(String.class);

            return Shape.valueOf(shape.toUpperCase());
        }
    } 