Afinal快速开发框架使用：
   1.添加网络权限和读写SD卡的权限
   2.引入Jar包

Afinal-FinalActivity，Activity继承FinalActivity，不用findViewById 和setonClickListener，使用注解的方式实现UI和事件的绑定，关键代码：




      public class MainActivity extends FinalActivity {

    @ViewInject(id = R.id.btn_finalActivity,click = "btn_finalActivityClick")
    Button btn_finalActivity;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        KLog.print("onCreate");
    }

    public void btn_finalActivityClick(View view){
        KLog.D("btn_finalActivityClick"+"测试 成功");
        btn_finalActivity.setText("测试 成功");
    }
      }

