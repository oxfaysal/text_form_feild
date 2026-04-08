# Dynamic Text Form Feild


## Wrap with Form widget 
```
Form(
                key: _formKey,
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Center(
                      child: Text(
                        "রেজিষ্টার করুন",
                        style: TextStyle(
                          fontFamily: BanglaFonts.shadhinata,
                          fontSize: 24,
                          color: Colors.white,
                        ),
                      ),
                    ),
          
                    SizedBox(height: 20),
          
                    _buildTextField(
                      nameController,
                      "নাম দিন",
                      Icons.person,
                      TextInputType.name,
                      validator: (value) {
                        if (value == null || value.isEmpty) {
                          return 'আপনার নাম লিখুন';
                        }
                        return null;
                      },
                    ),
          
                    SizedBox(height: 12),
          
                    _buildTextField(
                      phoneController,
                      "নাম্বার দিন",
                      Icons.call,
                      TextInputType.phone,
                      validator: (value) {
                        final regExp = RegExp(r'^(?:\+88|88)?(01[3-9]\d{8})$');
          
                        if (value == null || value.isEmpty) {
                          return 'আপনার নম্বরটি লিখুন';
                        } else if (!regExp.hasMatch(value)) {
                          return 'সঠিক বাংলাদেশি নম্বর দিন (যেমন: 017xxxxxxxx)';
                        }
                        return null;
                      },
                    ),
          
                    SizedBox(height: 12),
          
                    _buildTextField(
                      emailController,
                      "ইমেইল দিন",
                      Icons.email,
                      TextInputType.emailAddress,
                      validator: (value) {
                        final regex = RegExp(
                          r"^[a-zA-Z0-9.a-zA-Z0-9.!#$%&'*+-/=?^_`{|}~]+@[a-zA-Z0-9]+\.[a-zA-Z]+",
                        );
          
                        if (value == null || value.isEmpty) {
                          return 'আপনার ইমেইলটি লিখুন';
                        } else if (!regex.hasMatch(value.toLowerCase())) {
                          return 'সঠিক ইমেইল এড্রেস প্রদান করুন';
                        }
                        return null;
                      },
                    ),
          
                    SizedBox(height: 12),
          
                    _buildTextField(
                      passwordController,
                      "পাসওয়াড দিন",
                      Icons.lock,
                      TextInputType.visiblePassword,
                      validator: (value) {
                        final regex = RegExp(
                          r'^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$',
                        );
          
                        if (value == null || value.isEmpty) {
                          return 'পাসওয়ার্ড খালি রাখা যাবে না';
                        } else if (!regex.hasMatch(value)) {
                          return 'পাসওয়ার্ডে অন্তত ১টি বড় হাত, ছোট হাত, সংখ্যা এবং স্পেশাল চিহ্ন থাকতে হবে';
                        }
                        return null;
                      },
                    ),
          
                    SizedBox(height: 12),
          
                    _buildTextField(
                      confirmPasswordController,
                      "আবার পাসওয়াড দিন",
                      Icons.lock,
                      TextInputType.visiblePassword,
                      validator: (value) {
                        if (value == null || value.isEmpty) {
                          return 'পাসওয়ার্ড খালি রাখা যাবে না';
                        } else if (value != passwordController.text) {
                          return 'পাসওয়ার্ড দুটি মেলেনি, আবার চেক করুন';
                        }
                        return null;
                      },
                    ),
          
                    SizedBox(height: 40),

                    ElevatedButton(
                      onPressed: () {
                        if (_formKey.currentState!.validate()) {
                          context.read<UserCubit>().registerUser();
                        }
                      },
                      style: ElevatedButton.styleFrom(
                        backgroundColor: Colors.lightBlue,
                        foregroundColor: Colors.white,
                        shape: RoundedRectangleBorder(
                          borderRadius: BorderRadius.circular(10),
                        ),
                      ),
                      child: const Text("Register"),
                    ),
                  ],
                ),
              )
```

## Customizable TextFeild

```
Widget _buildTextField(
    TextEditingController controller,
    String hint,
    IconData icon,
    TextInputType type, {
    String? Function(String?)? validator,
  }) {
    return TextFormField(
      autovalidateMode: AutovalidateMode.onUserInteraction,
      controller: controller,
      style: TextStyle(color: Colors.white, fontFamily: BanglaFonts.shadhinata),
      decoration: InputDecoration(
        prefixIcon: Icon(icon, color: Colors.white70, size: 18),
        hint: Text(hint, style: TextStyle(color: Colors.white54, fontFamily: BanglaFonts.shadhinata)),
        border: OutlineInputBorder(
          borderRadius: BorderRadius.all(Radius.circular(10)),
          borderSide: BorderSide(color: Colors.lightBlueAccent.withAlpha(120)),
        ),
        enabledBorder: OutlineInputBorder(
          borderRadius: BorderRadius.all(Radius.circular(10)),
          borderSide: BorderSide(color: Colors.lightBlueAccent.withAlpha(120)),
        ),
        focusedBorder: OutlineInputBorder(
          borderRadius: BorderRadius.all(Radius.circular(10)),
          borderSide: BorderSide(color: Colors.white70),
        ),
        errorBorder: OutlineInputBorder(
          borderRadius: BorderRadius.all(Radius.circular(10)),
          borderSide: BorderSide(color: Colors.redAccent),
        ),
        errorStyle: TextStyle(
          color: Colors.redAccent,
          fontFamily: BanglaFonts.shadhinata,
        ),
      ),
      keyboardType: type,
      maxLines: 1,
      validator: validator,
    );
  }
```


## RegExp

```
/// Phone (Bangladeshi Number Only)
final regExp = RegExp(r'^(?:\+88|88)?(01[3-9]\d{8})$');


/// Email
final regex = RegExp(r"^[a-zA-Z0-9.a-zA-Z0-9.!#$%&'*+-/=?^_`{|}~]+@[a-zA-Z0-9]+\.[a-zA-Z]+",);


/// Password
final regex = RegExp(r'^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$',);

```






