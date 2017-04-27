Welcome to the aurelia-deep-validator wiki!

The library allows you to create Validator Factories for view models.  It relies upon the Binding Engine from the 'aurelia-framework'. 

We introduce the concept of Rule-Sets, Rule-Chains and Rules.  

Each rule has access to the full model scope as well as it's local scope.

Example Model

    export class UserPackCreateRequestModel {
         constructor() {
              this.serials = new Array<SerialModel>();
         }

         public codeScheme: string;
         public codeValue: string;
         public doses: number;
         public batchId: string;
         public batchExpiry: string;
         public serials: Array<SerialModel>;

         public orgType: string;
         public isCreating: boolean;
    }

Example Validator Factory

    @autoinject()
    export class UserPackCreateRequestModelValidatorFactory
        extends ValidatorFactory<UserPackCreateRequestModel> {

    constructor(e: BindingEngine) {
        super(e);

        this.ruleSets.set("codeScheme", this.createRuleSet([
            this.createRuleChain([
                this.rules.NotNullOrEmpty("scheme required"),
                this.rules.In(EnvConfig.emvsSchemes, "invalid scheme type")
            ])
        ], ["codeScheme"]));
        this.ruleSets.set("codeValue", this.createRuleSet([
            this.createRuleChain([
                this.rules.NotNullOrEmpty("value required"),
                this.rules.LengthEqualTo(14),
                this.rules.IntegerOnly(),
                this.rules.HasValidGTINChecksum()
            ], this.rules.CustomRule((v, n, p, k) => v.instance.codeScheme == 'GTIN')),
            this.createRuleChain([
                this.rules.NotNullOrEmpty("value required"),
                this.rules.HasValidPPNCharacters(),
                this.rules.LengthBetween(12, 22),
                this.rules.HasValidPPNChecksum()
            ], this.rules.CustomRule((v, n, p, k) => v.instance.codeScheme == 'PPN'))
        ], ["codeScheme", "codeValue"]));
        this.ruleSets.set("doses", this.createRuleSet([
            this.createRuleChain([
                this.rules.NotNull(),
                this.rules.IntegerOnly(),
                this.rules.Between(1, 10000)
            ])
        ], ["doses"]));
        this.ruleSets.set("batchId", this.createRuleSet([
            this.createRuleChain([
                this.rules.NotNullOrEmpty(),
                this.rules.LengthBetween(1, 20),
                this.rules.Matches(/^[0-9A-Za-z.-]+$/, "invalid characters")
            ])
        ], ["batchId"]));
        this.ruleSets.set("batchExpiry", this.createRuleSet([
            this.createRuleChain([
                this.rules.NotNullOrEmpty(),
                this.rules.LengthEqualTo(6, "invalid gs1 date format"),
                this.rules.CustomRule((v, n, p, k) => {
                    var dateStr;
                    if (p.substr(4, 2) == '00') {
                        dateStr = '20' + p.substr(0, 2) + '-' + p.substr(2, 2) + '-01';
                    } else {
                        dateStr = '20' + p.substr(0, 2) + '-' + p.substr(2, 2) + '-' + p.substr(4, 2);
                    }
                    try {
                        var newDate = new Date(dateStr);
                        if (newDate.toISOString().substr(0, 10) == dateStr)
                            return true;
                    }
                    catch (ex) {
                    }
                    return false;
                }, "invalid gs1 date")
            ])
        ], ["batchExpiry"]));
        this.ruleSets.set("serials", this.createRuleSet([
            this.createRuleChain([
                this.rules.NotNull(),
                this.rules.LengthGreaterThan(0, "at least one required"),
                this.rules.CustomRule((v, n, p, k) => {
                    let set = new Set<string>();
                    let duplicates = false;
                    let i = 0;
                    for (var sm of <Array<SerialModel>>p) {
                        if (set.has(sm.id)) {
                            duplicates = true;
                            v.errors[k + "[" + i + "].id$"] = "duplicate";
                        } else {
                            v.errors[k + "[" + i + "].id$"] = "";
                        }
                        i++;
                        set.add(sm.id);
                    }
                    return !duplicates;
                }, "duplicate ids not allowed")
            ])
        ], ["serials", "serials[$].id"]));
        this.ruleSets.set("serials[$].id", this.createRuleSet([
            this.createRuleChain([
                this.rules.NotNullOrEmpty(),
                this.rules.LengthBetween(1, 20),
                this.rules.Matches(/^[a-zA-Z0-9]+$/, "invalid characters")
            ])
        ], ["serials[$].id"]));
        }
    }

Example of How to create validator in component/page

    import {Validator} from 'aurelia-deep-validator';
    import {UserPackCreateRequestModel, UserPackCreateRequestModelValidatorFactory} from './resources/models';

    @autoinject()
    export class MyComponent {

    constructor(private _pcmVF: UserPackCreateRequestModelValidatorFactory) { }
    
    public pcm: UserPackCreateRequestModel;
    public pcmValidator: Validator<UserPackCreateRequestModel>;

    attached() {
        this.pcm = new UserPackCreateRequestModel();
        this.pcmValidator = this._pcmVF.createValidator(this.pcm);
    }

    detached() {
        if (this.pcmValidator)
            this.pcmValidator.dispose();
    }

    public sendRequest(): void {
       if (this.pcm.isCreating)
            return;

       if (this.pcmValidator.validate()) {
            this.pcm.isCreating = true;

            // model is okay! send data here

       } else {

            // inform ui of error - via toast etc
            alert('please resolve all errors');
        }
      }
     }

Example of how to bind error messages in UI

    <div class="row">
                <div class="input-field">
                    <label data-error.bind="pcmValidator.errors.codeScheme || pcmValidator.errors.codeValue || ''">Code</label>
                    <div class="code-input-left">
                        <select select-component id="pack_create_request_scheme_select" value.bind="pcm.codeScheme">
                            <option value="" selected></option>
                            <option repeat.for="opt of schemeTypeOptions" value="${opt}">${opt}</option>
                        </select>
                    </div>
                    <div class="code-input-right">
                        <input type="text" value.bind="pcm.codeValue" />
                    </div>
                </div>
            </div>